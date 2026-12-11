# CHIP-2026-12: Post-Quantum Key Migration (PQKM) for Bitcoin Cash (BCH)

        Title: CHIP-2026-12: Post-Quantum Key Migration (PQKM) for Bitcoin Cash (BCH)
        First Submission Date: 2026-12-04
        Owners: bitcoincashautist (ac-A60AB5450353F40E)
        Type: Technical
        Layers: Consensus
        Version: 0.3
        Status: Draft

[(link to discussion)](https://bitcoincashresearch.org/t/chip-2026-12-post-quantum-key-migration-pqkm-for-bitcoin-cash-bch/2732)

## Summary

This proposal specifies a consensus-level key revocation and migration protocol enabling Bitcoin Cash (BCH) users to securely transition funds and contracts from exposed or compromised signature schemes—including pre-quantum rotation from exposed `secp256k1` keys to fresh hashed `secp256k1` keys today, and post-quantum transition after the emergence of a Cryptographically Relevant Quantum Computer (CRQC) to schemes defined under CHIP-2026-06.

Rather than encoding migration state inside complex contract layers, this CHIP treats the transition strictly as a **consensus key-migration database** paired with a **generalized Merkle-root transaction extension**:

- **Commit (`OP_CRYPTOCOMMIT`):** Users anchor unlinkable, signature-authenticated pre-commitments on-chain today as minimal 34-byte bare P2S dust outputs (`0x20 <32-byte C> OP_CRYPTOCOMMIT`, no tokens), tracked in the UTXO set with their exact creation height `Coin::nHeight`, with mandatory multi-mode signing formats supporting software wallets, legacy message signers, and immutable hardware wallets.
- **Reveal (`OP_CRYPTOMIGRATE` -> `migrations_db`):** After infrastructure activation, spending a mature pre-commitment UTXO forces a provably unspendable `0`-satoshi matching output (`<H(old_pk)> <H(new_pk)> OP_CRYPTOMIGRATE`) at the same index and inserts or overwrites an entry in a lightweight consensus index `migrations_db` (`H(old_pk) -> H(new_pk)`). Overwrites are permitted strictly when the revealing commitment is older under canonical `(commit_height, commit_txid, commit_vout)` ordering.
- **Spend (Generalized Merkle-Root TX Extension):** Legacy scripts continue to execute untouched with valid legacy signatures. Any `OP_CHECKSIG`, `OP_CHECKMULTISIG`, or `OP_CHECKDATASIG` invocation that evaluates `TRUE` on a standalone public key that is either **present in `migrations_db`** or **belongs to a deprecated scheme** additionally resolves its complete key-update chain in a canonical non-witness transaction appendix (`NW_migrations`, verifying height-based challenge windows directly against `migrations_db`) and verifies a corresponding migrated signature in a canonical witness appendix (`W_sigs`).

Because the mechanism operates uniformly at the `OP_*SIG` layer while preserving `OP_CHECKSIG = OP_SIGHASH + OP_CHECKDATASIG` composability, P2PK, P2PKH, bare/P2SH multisig, stateful CashTokens covenants, and `OP_CHECKDATASIG` oracles all migrate seamlessly without breaking transaction-shape invariants, and the exact same mechanism supports pre-Q-day key rotation as well as arbitrary multi-hop remigrations if any future post-quantum scheme is ever broken.

## Motivation

### The Quantum Threat and Limitations of Prior Proposals

Bitcoin Cash relies on ECDSA and Schnorr signatures over the secp256k1 elliptic curve. Shor's algorithm running on a sufficiently capable CRQC recovers private keys from exposed public keys in polynomial time, threatening:

- **P2PK outputs**, where the public key is exposed in the locking bytecode from creation.
- **Reused or spent-from P2PKH outputs**, where the public key was revealed on BCH or on another chain sharing the pre-fork UTXO set (such as BTC).
- **P2S and P2SH scripts** (including multisig, covenants, and `OP_CHECKDATASIG` oracles) whose locking bytecode or prior spends expose secp256k1 public keys.

Stewart et al. (2018) proposed a commit-delay-reveal scheme allowing holders of unexposed P2PKH outputs to migrate safely after Q-day. However, commit-delay-reveal executes immediately upon reveal: if an adversary derives an exposed public key and reveals first, the legitimate owner's funds are permanently lost. Conversely, contract-level challenge workarounds require duplicating consensus state in CashTokens, break covenant introspection (`OP_TXINPUTCOUNT`, `OP_OUTPUTBYTECODE`), and fail to protect `OP_CHECKDATASIG` oracles or large multisigs.

### User Personas and Goals

- **Active users** should migrate directly to post-quantum addresses (such as CHIP-2026-06 hybrid/SPHINCS+, Script SPHINCS+ P2SH32, or Quantumroot vaults) prior to Q-day.
- **Dormant, air-gapped, or tax-sensitive holders** wish to leave legacy UTXOs untouched while anchoring cheap, unlinkable cryptographic insurance that preserves ownership priority even if Q-day arrives unexpectedly.
- **Late-reacting users** benefit from consensus-enforced deprecation rules, height-based challenge windows, and herd-immunity deterrence created by the pool of unlinkable commitments.
- **Covenant, multisig, and oracle participants** require a transition mechanism that keeps legacy script execution and introspection invariants 100% intact and requires no pre-quantum coordination among co-signers.

### Cryptographic Agility Beyond secp256k1

Standardizing a one-off secp256k1 rescue would leave the network unprepared if a future post-quantum daily-driver scheme (for example, a lattice- or isogeny-based candidate added to the CHIP-2026-06 registry) suffers a classical, AI-assisted, or quantum cryptanalytic break. By supporting chained `H(pk_0) -> H(pk_1) -> ... -> H(pk_k)` lookups in `migrations_db`, this CHIP establishes a permanent cryptographic agility layer backed by conservative hash-based schemes (such as FIPS 205 SLH-DSA / SPHINCS+).

## Threat Model

We consider a Quantum-Capable Adversary (QCA) who can:

- Derive the private key corresponding to any exposed public key of a broken signature scheme (e.g., secp256k1 ECDSA/Schnorr via Shor's algorithm).
- Monitor the mempool, P2P network, and historical blockchain across BCH and related chains.
- Forge arbitrary valid signatures for any exposed public key of a broken scheme.
- Front-run mempool transactions or collude with block producers over short horizons.

We assume the QCA cannot:

- Break SHA-256 preimage resistance ($2^{128}$ quantum work via Grover's algorithm) or collision resistance.
- Rewrite deep blockchain history beyond practical reorganization limits (100+ blocks).
- Predict high-entropy secrets generated by honest users.
- Break the active target signature scheme in the CHIP-2026-06 registry (e.g., FIPS 205 SLH-DSA / SPHINCS+).

Note that RIPEMD-160 provides only ~80-bit quantum preimage resistance under Grover's algorithm. Accordingly, all new cryptographic commitments and `migrations_db` keys in this proposal use SHA-256 exclusively.

## Protocol Overview

The protocol operates across three deployment phases and three consensus primitives:

1. **Pre-Activation (Immediate, upon opcode reservation):** Users publish 34-byte bare P2S dust outputs (`0x20 <32-byte C> OP_CRYPTOCOMMIT`, no tokens). Because `OP_CRYPTOCOMMIT` is a disabled/unassigned opcode pre-activation, these outputs are provably unspendable while accumulating exact immutable block age (`Coin::nHeight`) in the UTXO set.
2. **Migration Infrastructure Activation (Pre-Q-Day, independent of CHIP-2026-06):**
    - **Reveal (`OP_CRYPTOMIGRATE`):** Spending a mature `OP_CRYPTOCOMMIT` UTXO proves knowledge of `(old_pk, secret, new_pk_hash, sig_payload)` and enforces a 1-to-1 paired prunable `0`-satoshi `<H(old_pk)> <H(new_pk)> OP_CRYPTOMIGRATE` output at matching index `i`, inserting or strictly-older-overwriting `migrations_db[H(old_pk)]`.
    - **Spend (Merkle-Root TX Extension):** Any transaction executing an `OP_CHECKSIG`, `OP_CHECKMULTISIG`, or `OP_CHECKDATASIG` that evaluates `TRUE` on a key present in `migrations_db` (or later, a deprecated scheme) continues to provide a valid legacy signature in `scriptSig`, and additionally attaches:
        - A canonically ordered **non-witness migration appendix (`NW_migrations`)** containing the full public-key update chain(s) verified against `migrations_db` and height-based challenge windows, ending at an active key not present in `migrations_db`.
        - A canonically ordered **witness appendix (`W_sigs`)** containing the terminal signature(s) keyed by `(SHA256(old_pk), target_digest)`.
3. **Scheme Deprecation (Upon Q-Day threat or scheduled phase-out):** Consensus marks standalone `secp256k1` (or any future broken scheme) as deprecated, making `migrations_db` resolution mandatory for all remaining standalone keys of that scheme.

## Deployment Roadmap

1. **Phase 1 — Opcode Reservation and Pre-Commitment Rollout (Immediate):** Reserve `OP_CRYPTOCOMMIT` and standardize the 34-byte bare P2S commitment format (`0x20 <32-byte C> OP_CRYPTOCOMMIT`, enabled by CHIP-2024-12) so wallets, hardware signers, and cold-storage users can begin aging commitments immediately.
2. **Phase 2 — Migration Infrastructure Activation (Pre-Q-Day, independent of CHIP-2026-06):** Activate `OP_CRYPTOCOMMIT` Reveal rules, `OP_CRYPTOMIGRATE`, `migrations_db`, the generalized `nVersion = 5` Merkle-root extension format, and per-`(scheme, opcode)` VM-limit accounting. Even before PQ signature schemes activate, holders of exposed P2PK, reused P2PKH, multisig, oracle, or immutable covenant keys can voluntarily rotate to fresh hashed `secp256k1` keys (`SHA256(new_pk)`) for 128-bit quantum preimage shielding, mature challenge windows with zero liquidity freeze, and live-test the full protocol on mainnet.
3. **Phase 3 — Stateless PQ Registry (CHIP-2026-06):** Activate generic `OP_*SIG` dispatch with FIPS 205 SLH-DSA / SPHINCS+ (`secp256k1 + SPHINCS+` hybrid) so users can target conservative post-quantum `new_pk` keys in new or chained pre-commitments. (Phases 2 and 3 may activate in either order or concurrently.)
4. **Phase 4 — Scheme Deprecation (Pre-Q-Day Scheduled or Emergency Upgrade):** Mark standalone `secp256k1` as deprecated, requiring `migrations_db` resolution for all remaining standalone `secp256k1` spends (with a recommended 12+ month notice period where feasible; may be bundled with Phase 2 in an emergency Q-day fork).
5. **Phase 5 — Future Agility:** Add lighter stateless schemes to the CHIP-2026-06 registry as cryptanalysis matures; users retain `OP_CRYPTOCOMMIT` and multi-hop `migrations_db` chains as permanent insurance against any future cryptographic break.

## Technical Specification

### 1. Reserved Opcodes

This CHIP reserves two opcodes from the disabled/unassigned opcode space (explicitly **not** `OP_NOP4`–`OP_NOP10`, which are spendable by miners prior to activation):

- `OP_CRYPTOCOMMIT` (opcode byte `TBD_1`): Consensus-invalid to execute prior to protocol activation. Under CHIP-2024-12 (P2S), 34-byte outputs of the form `0x20 <32-byte C> OP_CRYPTOCOMMIT` are standard to relay and mine immediately, and because they do not begin with `OP_RETURN`, full nodes insert them into the UTXO set with their exact creation height `Coin::nHeight`.
- `OP_CRYPTOMIGRATE` (opcode byte `TBD_2`): Provably unspendable output marker (identical to `OP_RETURN` for UTXO-set pruning: never inserted into the UTXO set, always fails if ever executed). Used solely to commit revealed key-migration transitions into the block stream and indexers.

### 2. Commitment Construction and Pre-Commit Output (Pre-Activation)

All variable-length integers in this specification use Bitcoin's canonical minimal `CompactSize` encoding, and `varbytes(x)` denotes `CompactSize(|x|) || x`.

Let `old_pk` be the exact serialized public key bytes being protected:

- For legacy `secp256k1`: the exact `STRICTENC` 33-byte compressed (`0x02`/`0x03`) or 65-byte uncompressed (`0x04`) public key as used in the locking/unlocking script (removing ambiguity between 2009–2012 uncompressed P2PK keys and modern compressed P2PKH keys).
- For CHIP-2026-06 schemes (in future remigrations): the exact scheme-prefixed public key byte string.

Let `new_pk` be a public key belonging to any active, non-deprecated signature scheme—either a fresh unexposed `secp256k1` key (for pre-deprecation rotation / 128-bit SHA-256 quantum shielding) or an active CHIP-2026-06 stateless PQ or hybrid key—and let:

$$
\text{old\_pk\_hash} = \text{SHA256}(\text{old\_pk})
$$

$$
\text{new\_pk\_hash} = \text{SHA256}(\text{new\_pk})
$$

Let `secret` be a 32-byte high-entropy secret known only to the owner. For HD wallets, `secret` SHOULD be derived deterministically from the master seed or a dedicated hardened derivation path (never from a non-hardened `xpriv` concatenated with a child private key, which would allow `xpriv` recovery if `xpub` leaks and the child key is quantum-cracked). Signing MUST use deterministic nonce generation (e.g., RFC 6979 for ECDSA/Schnorr) so commitments remain seed-recoverable without separate backup state.

To prevent **pre-quantum commitment squatting** (where an adversary scrapes exposed public keys before Q-day and pre-commits dust to accumulate fake pre-quantum age), the commitment MUST embed a signature payload `sig_payload = sig_mode || sigma` created by `old_sk` at commitment time, where `sig_mode` is a mandatory 1-byte consensus mode selector:

$$
m = \text{SHA256}(\text{"BCH-CRYPTO-MIGRATE-v1"} \parallel \text{varbytes}(\text{old\_pk}) \parallel \text{secret} \parallel \text{new\_pk\_hash})
$$

$$
\text{sig\_payload} = \text{sig\_mode} \parallel \sigma
$$

$$
C = \text{SHA256}(\text{varbytes}(\text{old\_pk}) \parallel \text{secret} \parallel \text{new\_pk\_hash} \parallel \text{varbytes}(\text{sig\_payload}))
$$

Full nodes MUST enforce all three consensus `sig_mode` formats (unrecognized `sig_mode` bytes are consensus-invalid):

| sig_mode | Target Signer Class | Signed Digest and Encoding of sigma |
| --- | --- | --- |
| 0x00 | Software wallets and PQ remigrations (compact) | OP_CHECKDATASIG-style signature (no trailing sighash byte: 64-byte Schnorr or LOW_S STRICTENC DER ECDSA for secp256k1; scheme verifier for CHIP-2026-06) directly over 32-byte m |
| 0x01 | Legacy hardware wallets with signmessage (secp256k1 only) | 65-byte recoverable ECDSA signature (header, r, s with LOW_S) over HASH256(0x18, "Bitcoin Signed Message:\n", 0x56, "BCH-CRYPTO-MIGRATE-v1:", lowercase_hex(m)); recovered pubkey (respecting compressed flag in header) MUST equal old_pk |
| 0x02 | Immutable TX-only hardware wallets and HSMs (secp256k1 only) | Standard OP_CHECKSIG signature with trailing 0x41 (SIGHASH_ALL + SIGHASH_FORKID) byte (65-byte Schnorr or LOW_S STRICTENC DER ECDSA + 0x41) over the BIP-143 sighash of deterministic virtual_tx spending virtual_prev_tx |

**Deterministic Virtual Transaction Construction (`sig_mode = 0x02`):** Because hardware signers typically verify `HASH256(prev_tx) == input.prev_txid` to authenticate the spent input value, `sig_mode = 0x02` defines a deterministic, provably unmineable two-transaction pair reconstructed at Reveal time from `(old_pk, secret, new_pk_hash)` with zero extra on-chain data:

- **`virtual_prev_tx`:** `nVersion = 1` (`0x01000000`), 1 input with `prev_txid = 0x00..00` (32 zero bytes), `prev_vout = 0x00000000` (not `0xffffffff`, making it consensus-invalid as both a regular transaction and a coinbase transaction so it can never exist on BCH or BTC), `scriptSig = 0x35 || "BCH-CRYPTO-MIGRATE-v1" || secret` (53 bytes), `nSequence = 0xffffffff`; 1 output with `value = 1000` satoshis (`uint64 LE`) and `scriptPubKey = P2PKH(old_pk)` (`OP_DUP OP_HASH160 0x14 <HASH160(old_pk)> OP_EQUALVERIFY OP_CHECKSIG`); `nLockTime = 0`.
- **`virtual_tx`:** `nVersion = 1`, 1 input spending `HASH256(virtual_prev_tx):0` with `nSequence = 0xffffffff`; 1 output with `value = 0` satoshis and `scriptPubKey = OP_RETURN 0x20 <new_pk_hash>`; `nLockTime = 0`. Signed using BIP-143 `SIGHASH_ALL | SIGHASH_FORKID` (`0x41`), `scriptCode = P2PKH(old_pk)`, and `value = 1000` satoshis. (Using `P2PKH(old_pk)` works for hardware signers protecting either P2PK or P2PKH keys; firmware compatibility with sole `OP_RETURN` outputs should be validated across target hardware devices prior to lock-in.)

**Pre-Commitment Output Rules:** Any transaction may create one or more pre-commitment outputs at any output index. A valid pre-commitment UTXO MUST carry:

- **No CashTokens** (`token_data == none`), and
- The exact 34-byte bare P2S locking bytecode:

```text
0x20 <32-byte C> OP_CRYPTOCOMMIT
```

Standardness/relay policy requires normal dust value (`>= 546` satoshis), while consensus permits any `value >= 0`. No restrictions are imposed on the pre-commitment transaction's input count, output count, or other outputs. Wallets MUST NOT fund a pre-commitment output by spending from the unexposed P2PKH key being protected, as doing so would expose `old_pk` and compromise commitment unlinkability. Because every commitment is independent and unlinkable, holders MAY anchor multiple pre-commitments for the same `old_pk` targeting different future schemes over time and later reveal whichever target they prefer.

### 3. Consensus Key-Migration Database (`migrations_db`)

Upon protocol activation, full nodes maintain a lightweight consensus key-value index `migrations_db` alongside the UTXO set (`chainstate`), with matching block undo records stored in `rev*.dat` so chain reorganizations deterministically revert any insertions or overwrites.

Each record in `migrations_db` is fixed-width (112 bytes total: 32-byte key + 80-byte value):

| Field | Size | Encoding / Description |
| --- | --- | --- |
| key | 32 bytes | SHA256(old_pk) |
| new_pk_hash | 32 bytes | SHA256(new_pk) |
| commit_height | 4 bytes | uint32 LE, Coin::nHeight of the revealed OP_CRYPTOCOMMIT UTXO |
| commit_txid | 32 bytes | TXID of the transaction that created the OP_CRYPTOCOMMIT UTXO |
| commit_vout | 4 bytes | uint32 LE, output index of the OP_CRYPTOCOMMIT UTXO |
| first_reveal_height | 4 bytes | uint32 LE, block height of the initial reveal for SHA256(old_pk) |
| last_reveal_height | 4 bytes | uint32 LE, block height of the most recent reveal/overwrite |

**Canonical Commitment Ordering (Strict Ratchet):** Given two commitments $A$ and $B$ for the same `SHA256(old_pk)`, $A$ is **strictly older** than $B$ ($A \prec B$) if and only if:

$$
(A.\text{commit\_height},\ A.\text{commit\_txid},\ A.\text{commit\_vout}) <_{\text{lex}} (B.\text{commit\_height},\ B.\text{commit\_txid},\ B.\text{commit\_vout})
$$

comparing `commit_height` ascending, then `commit_txid` as an unsigned 256-bit integer ascending, then `commit_vout` ascending.

### 4. Reveal Phase (`OP_CRYPTOCOMMIT` -> `OP_CRYPTOMIGRATE`)

After infrastructure activation, executing `OP_CRYPTOCOMMIT` in **any** context other than an input whose UTXO locking bytecode is the exact 34-byte bare P2S template (`0x20 <32-byte C> OP_CRYPTOCOMMIT`, with `token_data == none`) is **consensus-invalid** (forbidding P2SH-wrapped or multi-opcode scripts).

Spending a valid `OP_CRYPTOCOMMIT` UTXO at input index `i` (with prevout `(commit_txid, commit_vout)` and UTXO birth height `commit_height = inputs[i].utxo.nHeight`) is valid if and only if all of the following hold:

1. **Maturity Check (Reorg Safety):** The pre-commitment UTXO MUST have at least `MATURITY_FLOOR = 100` confirmations (`current_block_height - commit_height >= 100`), matching Bitcoin Cash coinbase maturity rules.
2. **Preimage Verification and Stack Discipline:** The unlocking script pushes `(old_pk, secret, new_pk_hash, sig_payload)` (with `secret.length == 32`, `new_pk_hash.length == 32`, and `sig_payload.length >= 1`), followed by the locking script pushing `C` and executing `OP_CRYPTOCOMMIT` (stack top-to-bottom: `[C, sig_payload, new_pk_hash, secret, old_pk]`). `OP_CRYPTOCOMMIT` pops all 5 items, recomputes $m$ and $C$, verifies `C == committed_C`, and pushes `TRUE` (`0x01`) upon success so `CLEANSTACK` is satisfied.
3. **Signature Verification:** `sig_payload = sig_mode || sigma` MUST verify under `old_pk` according to the mandatory `sig_mode` rules in Section 2 (`0x00`, `0x01`, or `0x02`), dispatching `old_pk` between `STRICTENC` `secp256k1` keys (33-byte `0x02`/`0x03` or 65-byte `0x04`) and CHIP-2026-06 scheme-prefixed keys. Signature verification cost is accounted under the per-`(scheme, opcode)` VM-limits budget (Section 7).
4. **Strict Bidirectional 1-to-1 Prunable Output Enforcement (Anti-Front-Running and Anti-Spam):**
    - Every `OP_CRYPTOCOMMIT` input at index `i` MUST have a matching output at `outputs[i]` with `value == 0` satoshis (the spent commitment dust contributes to transaction fees), **no CashTokens**, and exact 67-byte provably unspendable locking bytecode:

```text
0x20 <32-byte SHA256(old_pk)> 0x20 <32-byte new_pk_hash> OP_CRYPTOMIGRATE
```

    - Conversely, **any transaction output containing `OP_CRYPTOMIGRATE` at index `j` is consensus-invalid unless `inputs[j]` exists and is a valid `OP_CRYPTOCOMMIT` reveal input producing that exact 67-byte output.** This guarantees that every `OP_CRYPTOMIGRATE` output in the block stream corresponds to a genuine `migrations_db` state transition and eliminates forged reveal-alarm spam against watchtowers and lightweight indexers.
5. **Strict Ratchet Update to `migrations_db` (CTOR Processing Order):**
    - If `SHA256(old_pk)` is **not** present in `migrations_db`: insert the record with `first_reveal_height = last_reveal_height = current_block_height`.
    - If `SHA256(old_pk)` **is** present as existing record $E$: the reveal transaction is **consensus-invalid** unless `(commit_height, commit_txid, commit_vout) < (E.commit_height, E.commit_txid, E.commit_vout)`. If strictly older, overwrite `new_pk_hash`, `commit_height`, `commit_txid`, `commit_vout`, preserve `first_reveal_height`, and set `last_reveal_height = current_block_height`.
    - Within a block, `migrations_db` updates are processed strictly in **canonical block order (CTOR, ascending `TXID`)** and, within each transaction, strictly in **input index order (`0 .. vin.size() - 1`)**. If multiple reveals for the same `SHA256(old_pk)` appear in the same block or transaction, each subsequent reveal in `(CTOR, input_index)` order MUST be strictly older than the preceding one. (Block-template builders SHOULD treat competing mempool reveals for the same `SHA256(old_pk)` as directional conflicts under CTOR.)

### 5. Height-Based Challenge Windows (Evaluated Natively at Spend Time)

Challenge windows require no separate challenge contracts or UTXO movement. Whenever a spend at block height `H_spend` relies on a `migrations_db` record $M$ while validating an input UTXO created at block height `utxo_height = Coin::nHeight`, consensus enforces two block-height maturity inequalities:

$$
H_{\text{spend}} \ge M.\text{first\_reveal\_height} + W(\text{utxo\_height},\ M.\text{first\_reveal\_height})
$$

$$
H_{\text{spend}} \ge M.\text{last\_reveal\_height} + W_{\text{reset}}
$$

where $W_{\text{reset}}$ (e.g., `4320`–`26280` blocks, ~1–6 months) guarantees reaction time after any contention overwrite without allowing stackable window extensions, and $W$ scales with the target UTXO's age at the time of initial reveal to establish a first-in-last-out (FILO) throttle that remains accurate across all future remigrations:

| Target UTXO Age Class | Creation Height Condition | Suggested Initial Window W | Rationale |
| --- | --- | --- | --- |
| Ancient (2009-2012) | utxo_height <= 214000 | 105120-157680 blocks (~24-36 months) | Deep cold storage or inheritance recovery |
| Dormant (>2 years old at reveal) | utxo_height > 214000 and utxo_height + 105120 <= M.first_reveal_height | 52560 blocks (~12 months) | Inactive holders need substantial reaction time across any future remigration |
| Recently active | utxo_height > 214000 and utxo_height + 105120 > M.first_reveal_height | 12960 blocks (~3 months) | Active holders monitor alerts promptly |

Because `M.first_reveal_height` is immutable once the initial reveal confirms, delaying a reveal can never shorten a UTXO's challenge window, and UTXOs created *after* a mature migration incur zero additional delay. Exact height thresholds and window constants (including `W_reset`) are configurable prior to consensus lock-in. Timelocked UTXOs (`CLTV`/`CSV`) remain protected for their entire remaining timelock duration because an owner can overwrite `migrations_db` at any time before the timelock expires.

### 6. Generalized Merkle-Root Transaction Extension Format (`nVersion = 5`)

Because historical transactions with `nVersion = 3` and `nVersion = 4` exist on-chain prior to BCH's `1 <= nVersion <= 2` consensus enforcement, this CHIP uses `nVersion = 5` (4-byte little-endian `0x05000000`)—the first historically unused transaction version—to activate a generalized transaction extension format. BIP-68 relative lock-time (`CSV`) rules continue to apply to `nVersion = 5` transactions (since `nVersion >= 2`).

An `nVersion = 5` transaction serializes the standard legacy body verbatim followed by typed non-witness and witness extension leaves (with canonical minimal `CompactSize` encoding required for all counts and byte lengths):

```text
[Legacy Body: nVersion (5) | vin | vout | nLockTime]
[Non-Witness Leaf Count: CompactSize M]
[Non-Witness Leaves: NW_1 .. NW_M]   // each leaf X encoded as: type (1B) || varbytes(payload)
[Witness Leaf Count: CompactSize K]
[Witness Leaves: W_1 .. W_K]         // each leaf X encoded as: type (1B) || varbytes(payload)
```

To eliminate dual encodings, an `nVersion = 5` transaction with `M == 0 && K == 0` is consensus-invalid (extensionless transactions MUST continue using `nVersion = 1` or `2`).

**Domain-Separated Merkle-Root `TXID`:** Let $L_0 = \text{HASH256}(\text{Legacy Body})$ be the exact legacy transaction hash. For any extension leaf $X = \text{type} \parallel \text{CompactSize}(|\text{payload}|) \parallel \text{payload}$, define its domain-separated leaf hash as:

$$
H_{\text{leaf}}(X) = \text{HASH256}(\text{0x00} \parallel X)
$$

Define $\text{MerkleRoot}_{01}(h_1, \dots, h_n)$ over an ordered list of 32-byte hashes as:

- If $n = 0$: return $0^{32}$ (32 zero bytes).
- If $n = 1$: return $h_1$.
- If $n > 1$: pair adjacent nodes left-to-right; if the level has an odd count, pad the final pair with $0^{32}$ (never duplicating the trailing node, eliminating CVE-2012-2459-class ambiguities); hash each pair as $\text{HASH256}(\text{0x01} \parallel \text{left} \parallel \text{right})$; repeat until one 32-byte root remains.

Then compute:

$$
\text{appendix\_nw\_root} = \text{MerkleRoot}_{01}\big(H_{\text{leaf}}(\text{NW}_1),\ \dots,\ H_{\text{leaf}}(\text{NW}_M)\big)
$$

$$
\text{non\_witness\_root} = \text{HASH256}(\text{0x01} \parallel L_0 \parallel \text{appendix\_nw\_root})
$$

$$
\text{witness\_root} = \text{MerkleRoot}_{01}\big(H_{\text{leaf}}(W_1),\ \dots,\ H_{\text{leaf}}(W_K)\big)
$$

$$
\text{TXID} = \text{HASH256}(\text{0x02} \parallel \text{non\_witness\_root} \parallel \text{witness\_root})
$$

Key properties:

- **Zero structural collisions:** Distinct domain prefixes (`0x00` leaves, `0x01` internal nodes, `0x02` top root) and fixed `non_witness_root`/`witness_root` slots guarantee no collision between `(M=1, K=0)` and `(M=0, K=1)` or between leaves and internal nodes.
- **Constant-size $O(1)$ SPV proof for legacy body:** $L_0$ is always at fixed depth 2 below `TXID` (verified using just `appendix_nw_root` and `witness_root`), regardless of $M$ or $K$.
- **Clean witness separation:** `non_witness_root` and `witness_root` cleanly separate non-witness state extensions from trailing witness signatures, supporting 1-round multi-party signing and partial sighash modes.
- **Raised witness limits:** General transaction and witness size limits are raised on `nVersion = 5` transactions to accommodate large post-quantum multi-signature witness payloads (e.g., $m$-of-$n$ FIPS 205 SPHINCS+ multisigs exceeding 10 kB).

**Defined Appendix Leaf Types:** This CHIP defines two initial leaf types (remaining type bytes are reserved for future extensions):

1. **Non-Witness Leaf `type = 0x01` (`NW_migrations`):** Contains a non-empty list of public-key migration chains (`chain_count >= 1`):

```text
chain_count (CompactSize, >= 1)
for each chain:
    hop_count (1 byte, 1 <= hop_count <= MAX_MIGRATION_HOPS = 8)
    pk_0 (varbytes)            // original migrated/deprecated public key
    pk_1 (varbytes)            // intermediate or terminal migrated public key
    ...
    pk_{hop_count} (varbytes)  // terminal active public key (absent from migrations_db)
```

2. **Witness Leaf `type = 0x02` (`W_sigs`):** Contains a non-empty list of migrated witness signatures (`sig_count >= 1`) keyed by `(old_pk_hash, target_digest)`:

```text
sig_count (CompactSize, >= 1)
for each entry:
    old_pk_hash (32 bytes)    // SHA256(pk_0)
    target_digest (32 bytes)  // legacy_sighash (for OP_CHECKSIG/MULTISIG) or SHA256(msg) (for OP_CHECKDATASIG)
    sig (varbytes)            // canonical signature by terminal pk_{hop_count} (no trailing sighash byte)
```

**Consensus Anti-Malleation Rules (Canonical Ordering, Non-Emptiness, and Mandatory Consumption):**

- Every leaf type present MUST be recognized by consensus.
- `NW_1 .. NW_M` MUST be sorted strictly ascending by 1-byte `type` (implicitly forbidding duplicate types), and `W_1 .. W_K` MUST be sorted strictly ascending by 1-byte `type`.
- `NW_migrations` MUST have `chain_count >= 1`, chains MUST be sorted strictly ascending by `SHA256(pk_0)` (implicitly forbidding duplicate `pk_0`), no key may repeat within a single chain (`pk_a != pk_b` for `a != b`), and every chain MUST be referenced by at least one `TRUE` migrated/deprecated `OP_*SIG` evaluation.
- `W_sigs` MUST have `sig_count >= 1`, entries MUST be sorted strictly ascending by `(old_pk_hash, target_digest)` (implicitly forbidding duplicates), every `sig` MUST use its scheme's canonical non-malleable encoding (e.g., 64-byte Schnorr or `LOW_S` `STRICTENC` DER ECDSA for `secp256k1`, or canonical CHIP-2026-06 encoding), and every entry MUST be referenced by at least one `TRUE` migrated/deprecated `OP_*SIG` evaluation.
- All `CompactSize` integers MUST be minimally encoded, and no trailing bytes may remain after parsing `NW_migrations`, `W_sigs`, or the transaction itself.

Together, these rules eliminate all third-party `TXID` malleation vectors: every byte of `NW_migrations` is uniquely determined by `(Legacy Body, migrations_db)` at spend time, and entries in `W_sigs` cannot be reordered, duplicated, padded, or appended.

### 7. Migrated and Deprecated `OP_*SIG` Verification Rules

**Trigger Condition and Hybrid Compatibility:** Migration enforcement triggers whenever a standalone public key `old_pk` is **either**:

1. **Present in `migrations_db`** (`SHA256(old_pk)` exists in `migrations_db`—enabling voluntary pre-deprecation key rotation and quantum shielding to hashed `secp256k1` or PQ keys), **or**
2. **Belongs to a deprecated signature scheme** (once consensus marks standalone `secp256k1` or any future scheme as deprecated).

Under CHIP-2026-06 v0.2, compound hybrid keys (such as `secp256k1 + SLH-DSA / SPHINCS+`) enforce AND semantics and remain quantum-secure while their PQ leg is active; accordingly, hybrid keys with an active PQ leg are **not** triggered by standalone `secp256k1` deprecation (though they may still be voluntarily rotated via `migrations_db`).

**Uniform Execution Rule Across All Script Types:** Legacy script execution runs identically to today across P2PK, P2PKH, bare multisig, P2S, and P2SH inputs:

- A valid legacy signature MUST still be provided in `scriptSig` (preserving legacy script semantics, stack layout, `OP_SIZE` checks, and all covenant introspection invariants). Migrated wallets and `OP_CHECKDATASIG` oracles MUST therefore retain `old_sk` to dual-sign (`scriptSig` + `W_sigs`) while legacy UTXOs or covenants referencing `old_pk` remain active.
- Legacy introspection opcodes inspect only the Legacy Body (`vin`, `vout`) and remain oblivious to extension leaves.
- Whenever any invocation of `OP_CHECKSIG`, `OP_CHECKSIGVERIFY`, `OP_CHECKMULTISIG`, `OP_CHECKMULTISIGVERIFY`, `OP_CHECKDATASIG`, or `OP_CHECKDATASIGVERIFY` validates a standalone public key `old_pk` satisfying the trigger condition above and **evaluates to `TRUE`**—specifically, for `OP_CHECKMULTISIG(VERIFY)`, each individual `(sig, pk)` pair that matches and evaluates `TRUE` (checks returning `FALSE`, such as empty dummy slots under `NULLFAIL`, do not trigger migration enforcement)—the transaction MUST be `nVersion = 5` and consensus additionally enforces:

1. **Complete Migration Chain Resolution (`NW_migrations`):** Locate the chain in `NW_migrations` with `pk_0 == old_pk` and `1 <= hop_count <= 8` (no repeated keys within the chain). For every hop `j` from `0` to `hop_count - 1` (intermediate keys `pk_1 .. pk_{hop_count-1}` may be either deprecated or voluntarily rotated active keys):
    - Look up `M_j = migrations_db[SHA256(pk_j)]` (MUST exist).
    - Verify `M_j.new_pk_hash == SHA256(pk_{j+1})`.
    - Verify height-based challenge windows for the current input's `utxo_height = inputs[i].utxo.nHeight`:
        - `current_block_height >= M_j.first_reveal_height + W(utxo_height, M_j.first_reveal_height)`
        - `current_block_height >= M_j.last_reveal_height + W_reset`
    - For the terminal key `new_pk = pk_{hop_count}`:
        - Verify that `SHA256(new_pk)` is **not** present in `migrations_db` (guaranteeing full-chain resolution so a spender cannot stop early and bypass a subsequent rotation or revocation), and
        - Verify that `new_pk` belongs to an **active, non-deprecated signature scheme** (fresh `secp256k1` pre-deprecation, or an active CHIP-2026-06 PQ/hybrid scheme).
2. **Composable Witness Verification and Cross-Opcode Deduplication (`W_sigs`):** Preserve `OP_CHECKSIG = OP_SIGHASH + OP_CHECKDATASIG` composability by computing `target_digest` directly and verifying a matching entry `(SHA256(old_pk), target_digest, sig)` in `W_sigs` under `new_pk` using `OP_CHECKDATASIG`-style digest verification (no trailing sighash byte):
    - **For `OP_CHECKSIG` / `OP_CHECKMULTISIG`:** Set `target_digest = legacy_sighash`—the exact 32-byte `HASH256(preimage)` sighash digest already computed for this legacy signature check (capturing input outpoint, `scriptCode` / `OP_CODESEPARATOR`, value, `nSequence`, and `sighash_type`, without `scriptSig`).
    - **For `OP_CHECKDATASIG`:** Let `msg` be the exact message bytes passed to `OP_CHECKDATASIG` in Script, and set `target_digest = SHA256(msg)`.

    Because both opcodes verify `sig` over the identical 32-byte `target_digest` relation under `new_pk`, `W_sigs` achieves automatic witness deduplication:

    - **Preimage-extraction covenants (`OP_CHECKSIG` + `OP_CHECKDATASIG`):** Contracts that feed `SHA256(preimage)` into `OP_CHECKDATASIG` compute `SHA256(SHA256(preimage)) = legacy_sighash`, matching the exact same `W_sigs` entry as `OP_CHECKSIG` and saving an entire PQ signature per input.
    - **`OP_CHECKMULTISIG` + `OP_CHECKSIG` and repeated checks:** Reusing `old_pk` across multiple checks on the same `(sighash, OP_CODESEPARATOR)` or across multiple inputs checking the same `(old_pk, msg)` oracle attestation deduplicates to a single `W_sigs` entry.
    - **`SIGHASH_ANYONECANPAY` and deterministic `NW_migrations`:** Because `NW_migrations` is 100% deterministically fixed by `(Legacy Body, migrations_db)`, canonical sorting, and terminal-key absence, omitting `appendix_nw_root` from `target_digest` introduces zero malleability while allowing `SIGHASH_ANYONECANPAY` contributors to be aggregated with no special-case sighash rules. *(Forward-compatibility note: any future non-witness leaf type `type >= 0x03` carrying user-chosen data MUST specify its own signature commitment rule when present, leaving `NW_migrations`-only transactions untouched.)*

**VM-Limits and Verification-Budget Accounting:** To prevent CPU DoS attacks from heavy PQ witness verifications while supporting compact legacy `scriptSig` multisigs, this CHIP extends the CHIP-2024-07 VM-limits framework as follows:

- **Per-`(scheme, opcode)` cost table:** Signature-verification operation costs and SigChecks weights are parameterized by `(scheme, opcode)` rather than solely by `opcode` (applied uniformly to `W_sigs`, `OP_CRYPTOCOMMIT`, and CHIP-2026-06 checks).
- **Per-transaction verification caching and first-reference witness credit:** Each unique `(old_pk_hash, target_digest)` entry in `W_sigs` is cryptographically verified **at most once** per transaction, with its verified status cached for the duration of transaction validation. The entry's serialized byte size in `W_sigs` is credited into the input budget of the **first** input (in ascending input index order) that references it, and the `(scheme, opcode)` verification cost is charged on that first reference. Subsequent references to the same cached `(old_pk_hash, target_digest)` entry within the transaction pay only a minimal cache-lookup cost and receive zero additional witness-byte budget credit.

**Multisig and Multi-Hop Remigration:**

- **Uncoordinated $m$-of-$n$ multisig:** Each signer commits and reveals independently for their own `old_pk`. At spend time, whichever $m$ signers participate include their $m$ migration chains in `NW_migrations` and their $m$ signatures in `W_sigs`. Lost keys among the remaining $n - m$ signers never block migration, and crediting `W_sigs` bytes under raised witness limits removes the 10,000-byte `scriptSig` barrier for large PQ multisigs.
- **Arbitrary future remigrations:** If a migrated key `pk_1` (whether hashed `secp256k1` or a CHIP-2026-06 scheme) is later exposed, rotated, or deprecated, the owner reveals an aged `pk_1 -> pk_2` commitment into `migrations_db` and supplies the 2-hop chain `(pk_0 -> pk_1 -> pk_2)` in `NW_migrations` with a single `pk_2` signature in `W_sigs` (up to `MAX_MIGRATION_HOPS = 8`).

## Security Analysis

### Pre-Quantum Security

Because $\sigma$ signs a domain-separated digest of `(old_pk, secret, new_pk_hash)` and is hashed inside $C$, no adversary lacking `old_sk` can create a valid pre-commitment before Q-day. Pre-quantum commitment squatting against exposed P2PK or reused P2PKH keys is computationally infeasible. Furthermore, because `OP_CRYPTOCOMMIT` is a disabled/unassigned opcode pre-activation, commitments cannot be accidentally spent or swept by miners.

### Post-Quantum Security, Overwrite Guarantees, and Deterrence

Once a CRQC exists:

- **Unexposed P2PKH:** The public key remains hidden behind `HASH160` until spend time. An honest owner with an aged commitment wins immediately; even an uncommitted owner can commit, wait 100 blocks, and reveal after Q-day because attackers cannot target an unknown public key.
- **Exposed keys with pre-quantum commitments:** Any post-quantum commitment generated by a QCA necessarily has a strictly greater `commit_height` than the owner's pre-quantum commitment. Under canonical `(commit_height, commit_txid, commit_vout)` ordering:
    - Even if a QCA reveals their post-quantum commitment first, the honest owner simply executes their Reveal transaction at any point during the challenge window and **atomically overwrites `migrations_db[H(old_pk)]`** with their strictly older commitment.
    - Even if an owner sleeps past a QCA's initial window and loses one UTXO, revealing their older commitment upon waking immediately overwrites `migrations_db` and protects all remaining UTXOs, timelocked funds, and covenants under that key.
- **Deterrence through uncertainty:** Because all `OP_CRYPTOCOMMIT` outputs are publicly visible in count yet cryptographically unlinkable to specific public keys, a QCA deciding whether to expend quantum compute cracking an exposed key cannot know whether a strictly older pre-commitment exists. Combined with the 3–36 month height-based FILO windows, the expected return on attacking exposed addresses drops sharply.

### Mempool Front-Running, Malleability, and Griefing Resistance

- **Reveal front-running:** `OP_CRYPTOCOMMIT` deterministically enforces `outputs[i] == <H(old_pk)> <H(new_pk)> OP_CRYPTOMIGRATE` using the committed `new_pk_hash`. Front-running an owner's Reveal transaction in the post-quantum mempool merely executes the owner's exact migration update for them.
- **Last-block sniping & infinite window stacking:** Eliminated by comparing immutable `(commit_height, commit_txid, commit_vout)` and evaluating `H_spend >= max(first_reveal_height + W, last_reveal_height + W_reset)`. Because `first_reveal_height` is fixed and `W_reset` is measured from `last_reveal_height`, an attacker cannot stack extensions indefinitely, and once an honest pre-quantum commitment overwrites `migrations_db`, all post-quantum commitments are permanently rejected.
- **Appendix malleability:** Because consensus enforces strict canonical sorting for extension leaves (`type`), `NW_migrations` chains (`SHA256(pk_0)`), and `W_sigs` entries (`(old_pk_hash, target_digest)`), forbids empty leaves and non-canonical encodings, requires mandatory consumption of all leaves and entries, and uniquely determines `NW_migrations` from `(Legacy Body, migrations_db)` via full-chain terminal-key absence, third parties cannot reorder, mutate, duplicate, or append leaves or witness entries to alter `TXID`.

## Provenance, Salvage, and Cross-Chain BTC/BCH Dynamics

### Cost Asymmetry and the Provenance Spectrum

Post-Q-day, valid secp256k1 signatures create bilateral plausible deniability: an original owner moving funds can claim to be a quantum salvager, and a salvager can claim to be the original owner. However, `migrations_db` preserves an immutable, publicly auditable `commit_height` signal:

- An original owner publishes a pre-quantum commitment for dust (~546 satoshis), whereas a QCA must first expend quantum computation after Q-day and can only produce a strictly younger post-quantum `commit_height`.
- Coins migrated via pre-quantum commitments carry strong cryptographic provenance of original ownership. Coins migrated via unchallenged post-quantum commitments after surviving a 12–36 month FILO window align with established legal principles of abandoned-property salvage, creating a graduated provenance spectrum rather than binary tainting:

| Commitment Birth Height | Reveal / Overwrite History | Provenance Signal |
| --- | --- | --- |
| Years pre-quantum | Unchallenged or overwrote younger claim | Very likely original owner |
| Months pre-quantum | Unchallenged or overwrote younger claim | Likely original owner |
| Post-quantum | Unchallenged after full height window | Plausible abandoned-coin salvage |
| Post-quantum | Overwrote competing salvager | Demonstrated priority over competing salvagers |

### Cross-Chain Impact on Pre-Fork Coins (BTC/BCH)

For pre-fork UTXOs (2009–2017) existing on both BTC and BCH, if BTC adopts no transition mechanism and remains first-come-first-served, BTC harvests may subsidize a QCA's key-derivation cost. Two critical cross-chain effects follow:

1. **BCH protection remains intact for committed owners:** Because $\sigma$ is required inside $C$, a BTC-subsidized QCA still cannot pre-commit on BCH prior to cracking the key, so honest pre-quantum BCH commitments always overwrite post-quantum claims in `migrations_db`.
2. **BCH commitments as cross-chain legal evidence against BTC theft:**
    - Prior to reveal, unlinkable BCH commitments deter BTC salvagers who cannot verify whether a pre-fork key has been abandoned.
    - If a salvager sweeps a pre-fork UTXO on BTC, the original owner can reveal their pre-quantum BCH commitment (`commit_height < Q-day`, containing $\sigma$ anchored in BCH PoW). This breaks bilateral plausible deniability asymmetrically in the owner's favor, providing timestamped cryptographic proof of pre-Q-day control and non-abandonment to courts, exchanges, and counterparties.
    - Owners of already-exposed 2009–2012 P2PK keys—who sacrifice no privacy by revealing `old_pk`—can even **commit and publicly reveal on BCH pre-Q-day** without moving their BTC or BCH, creating an indexed `OP_CRYPTOMIGRATE` non-abandonment notice that good-faith salvagers can inspect beforehand.
    - Consequently, even BTC-only holders can purchase unlinkable, PoW-timestamped cryptographic ownership insurance for 546 satoshis of BCH dust.

## Risks and Trade-Offs

- **Off-UTXO reveal monitoring:** Because reveals update `migrations_db` via `OP_CRYPTOMIGRATE` without moving the target UTXO until the challenge window expires, cold-storage users should monitor `OP_CRYPTOMIGRATE` outputs indexed by `SHA256(old_pk)` (via wallets, explorers, or watchtower alert services) rather than checking only UTXO balances. Bidirectional 1-to-1 `OP_CRYPTOMIGRATE` enforcement ensures every observed output represents a real state transition.
- **Liquidity delay during transition:** The first spend after revealing a key incurs a 3–36 month height-based maturity delay depending on UTXO age at reveal (amortized across all UTXOs sharing that key; once mature, all subsequent spends proceed with zero delay). Activating migration infrastructure (Phase 2) ahead of deprecation (Phase 4) allows active users, multisigs, and oracles to mature windows before legacy spends are restricted.
- **Pre-deprecation partial-spend exposure for hashed `secp256k1` targets:** Users who rotate an exposed key to a fresh `secp256k1` key prior to CHIP-2026-06 should note that spending one UTXO exposes `new_pk` in `NW_migrations` (analogous to P2PKH address reuse); remaining UTXOs should be swept together or chained to another fresh key.
- **Reveal fee funding and pre-commit privacy:** Because `0`-satoshi `OP_CRYPTOMIGRATE` outputs are unspendable (no CPFP), reveal transactions during high-fee periods or large PQ remigrations should either use higher-value commitment UTXOs or attach a separate fee-paying input at an index other than `i`. Wallets must never fund a pre-commitment from the unexposed P2PKH key it protects.
- **Rare legacy covenant edge cases:** Immutable legacy covenants that strictly assert `OP_TXVERSION == 2` will not accept `nVersion = 5` transactions, and pre-May-2022 preimage-extraction covenants relying on publicly known dummy keys (e.g., `sk = 1, pk = G`) become griefable once `secp256k1` is deprecated (as anyone knowing `sk = 1` could migrate `G`). Holders of such contracts should migrate them prior to Phase 4 deprecation (or, if preserving a dummy key were ever desired, pre-commit `G` to a publicly disclosed keypair).
- **Large PQ remigrations and `scriptSig` element limits:** Under BCH's current 10,000-byte `MAX_SCRIPT_ELEMENT_SIZE` limit, `OP_CRYPTOCOMMIT` reveals accommodate `secp256k1`, ML-DSA, and `SLH-DSA-128s` signatures, but future remigrations *from* larger FIPS 205 parameter sets (`SLH-DSA-128f` / `192` / `256`, 17–50 kB) will require either raising script element limits (e.g., to 100,000 bytes as in TXv5) or adding an `nVersion = 5` witness-based reveal mode.
- **`migrations_db` and UTXO state considerations:** Every unique revealed `old_pk` adds one fixed 112-byte record to `migrations_db` (economically bounded by fee-paying 100-block-mature commitments), and future AssumeUTXO or UTXO-commitment schemes will need to commit to `migrations_db` alongside `chainstate`. Superseded or unrevealed target-hedging pre-commitments remain permanently unspendable dust UTXOs.
- **Opcode reservation coordination:** Because `OP_CRYPTOCOMMIT` outputs are created prior to full protocol activation, node maintainers and CHIP authors MUST preserve the reserved opcode byte across intervening annual upgrades and verify bare P2S relay acceptance across node implementations.

## Evaluation of Alternatives

### 1. Building on CHIP-2025-01 (TXv5) Detached Signatures

[CHIP-2025-01 (TXv5)](https://bitcoincashresearch.org/t/chip-2025-01-txv5-transaction-version-5/1490) proposes a comprehensive Version 5 transaction format featuring **detached signatures** appended after `nLockTime`, unified 100,000-byte bytecode/stack limits, non-push unlocking bytecode, read-only inputs, and fractional satoshi/CashToken encodings.

TXv5 shares an important structural insight with this proposal: trailing signature/witness data placed after `nLockTime` can be excluded from signing serialization (`SIGHASH_DETACHED`) while still being committed to by a single unified `TXID` (avoiding SegWit's dual-identifier split). In principle, TXv5 could be extended for post-quantum migration by lifting its 73-byte detached signature cap, adding a key-migration section before `nLockTime`, and routing deprecated `OP_*SIG` checks through detached signatures.

However, CHIP-2026-12 opts for a minimal, **generalized Merkle-root transaction extension** over depending on TXv5 for four reasons:

| Dimension | CHIP-2025-01 (TXv5) | CHIP-2026-12 Merkle-Root Extension |
| --- | --- | --- |
| Ecosystem upgrade surface | Rewrites entire TX encoding (1B version, fractional sats/tokens, sequence bitfield) | Leaves legacy v1/v2 body untouched (L_0 == legacy TXID); opt-in trailing leaves |
| Deployment coupling | Non-urgent long-term vision; high friction for wallets, exchanges, hardware signers | Urgency-decoupled; deployable rapidly ahead of a CRQC threat |
| Immutable covenant compatibility | Detached sigs replace scriptSig sigs with 1-2B indices; only SIGHASH_DETACHED (0x40); no OP_CHECKDATASIG | Retains legacy sig in scriptSig; preserves OP_SIZE checks, arbitrary sighash flags, and OP_CHECKDATASIG |
| Extensibility & SPV proofs | Flat HASH256 over full TX; adding new regions alters truncation/sighash rules | Typed Merkle leaves (non_witness_root + witness_root); constant 2-hash SPV proof for L_0 without downloading PQ witnesses |

- **Decoupling quantum readiness from a full encoding overhaul:** As noted in the TXv5 rationale and discussion, replacing the base transaction encoding imposes substantial coordination costs across exchanges, hardware wallets, and indexers, and is best deferred until network dominance makes broad ecosystem migration low-risk. Quantum defense cannot be gated on that timeline. Keeping the legacy transaction body byte-for-byte intact ensures zero disruption to standard transactions and existing parsing stacks when no migration leaves are attached.
- **Retroactive compatibility with immutable legacy contracts:** TXv5 detached signatures are designed for newly authored transactions that push a 1–2 byte index (`OP_0`–`OP_16`) *in place of* a signature in `scriptSig` under a single `SIGHASH_DETACHED` mode. Existing legacy covenants may hardcode `OP_SIZE` checks on 64-byte Schnorr signatures, rely on specific sighash flags (`SIGHASH_SINGLE`, `SIGHASH_ANYONECANPAY`), or verify off-chain oracle messages via `OP_CHECKDATASIG`. Keeping the legacy signature in `scriptSig` and matching PQ witness signatures by `(old_pk_hash, target_digest)` in `W_sigs` handles every pre-existing script unmodified.
- **Typed Merkle-tree extensibility and lightweight SPV verification:** Because TXv5 computes a flat `HASH256` across the entire transaction, introducing additional non-witness vs. witness regions later requires redefining sighash truncation boundaries. Separating `non_witness_root` (committing to `L_0` and `appendix_nw_root`) from `witness_root` yields a permanent, forward-compatible container: future non-witness and witness features slot in as typed leaves without modifying `TXID` or `SIGHASH` rules, and SPV/light clients can verify the legacy body (`L_0`) in 2 hashes against `TXID` without downloading multi-kilobyte PQ witness payloads.

### 2. Contract-Layer Migrations Using TXv5 Read-Only Inputs and CashTokens

An earlier iteration of this proposal (v0.1–v0.2) explored representing revealed credentials as CashTokens NFTs authenticated via TXID unpacking and referenced contention-free using **read-only inputs** (as proposed in TXv5 via sequence number bit 23).

While read-only inputs are valuable for new zero-knowledge and library-deduplication covenants, relying on them for legacy cryptographic migration introduces three problems:

- **Implicit-burn and introspection hazards for pre-existing covenants:** As identified during review of TXv5, injecting read-only inputs into `vin` can violate invariants of already-deployed covenants that enforce exact `OP_TXINPUTCOUNT` values or rely on sibling inputs implicitly burning CashTokens. Requiring locking-bytecode opt-in prefixes solves this for *future* covenants, but cannot retroactively protect immutable legacy covenants already on-chain.
- **Layer mixing and state duplication:** Tracking key-migration state inside CashTokens requires duplicating consensus history in UTXO metadata, enforcing rigid pre-commit transaction shapes for TXID unpacking, and splitting spend logic across separate P2PK/P2PKH vs. P2S/P2SH challenge paths (with external BCH bonds).
- **Superiority of a dedicated consensus index (`migrations_db`):** Treating key revocation/migration directly as a consensus database (`SHA256(old_pk) -> SHA256(new_pk)`) with prunable `OP_CRYPTOMIGRATE` outputs keeps `vin` completely untouched, evaluates FILO block-height windows natively at spend time, and handles P2PK, P2PKH, multisigs, covenants, and `OP_CHECKDATASIG` oracles uniformly.

### 3. Forward Compatibility and Convergence with TXv5

CHIP-2026-12 and CHIP-2025-01 are complementary rather than mutually exclusive:

- **Sub-CHIP synergy:** Independent, backwards-compatible components extracted from TXv5—specifically the **unified 100,000-byte bytecode/stack limits**—align directly with post-quantum signature and witness size needs.
- **Future TXv5 convergence:** Should a Version 5 core transaction encoding (compact headers, fractional satoshis/CashTokens) activate later, v5 transactions can adopt the exact same two-subtree Merkle-root extension framework—setting `L_0 = HASH256(v5_core_body)` and encoding TXv5's `Detached Signatures` cleanly as a typed witness leaf alongside `W_sigs`. Conversely, if TXv5 activates first, `NW_migrations` and `W_sigs` can be layered as Merkle-root appendices atop the v5 core body.
- **Version number coordination (`nVersion = 5`):** Both CHIP-2026-12 and CHIP-2025-01 target `nVersion = 5` as the first historically unused transaction version on BCH (historical `nVersion = 3` and `4` transactions exist on-chain). Whichever proposal activates first claims `nVersion = 5`; the subsequent upgrade either adopts the next free version (`nVersion = 6`) or converges both encodings under a unified `nVersion = 5` specification.

## References

- Stewart, I., Ilie, D., Zamyatin, A., Werner, S., Torshizi, M.F., & Knottenbelt, W.J. (2018). *Committing to Quantum Resistance: A Slow Defence for Bitcoin against a Fast Quantum Computing Attack*. IACR Cryptology ePrint Archive, 2018/213. [IACR ePrint 2018/213](https://eprint.iacr.org/2018/213)
- Dreyzehner, J. (2024–2025). *CHIP-2024-12 P2S: Pay to Script*. [Bitcoin Cash Research](https://bitcoincashresearch.org/t/chip-2024-12-p2s-pay-to-script/1451)
- Dreyzehner, J. (2025). *Quantumroot: Quantum-Secure Vaults for Bitcoin Cash*. [Quantumroot Blog](https://blog.bitjson.com/quantumroot/)
- mainnet_pat & bitcoincashautist (2026). *CHIP-2026-06: Post-Quantum and Hybrid Signatures*. [Bitcoin Cash Research](https://bitcoincashresearch.org/t/chip-2026-06-post-quantum-and-hybrid-signatures/1864)
- mainnet_pat (2026). *PostQuantum vault based on SPHINCS+ possible right now*. [Bitcoin Cash Research](https://bitcoincashresearch.org/t/postquantum-vault-based-on-sphincs-possible-right-now/2735)
- Google Quantum AI (2026). *Securing Elliptic Curve Cryptocurrencies against Quantum Vulnerabilities: Resource Estimates and Mitigations*. [Whitepaper PDF](https://quantumai.google/static/site-assets/downloads/cryptocurrency-whitepaper.pdf)
- bitcoincashautist (2023). *Quantum-resistant One-time-use Lock*. [Bitcoin Cash Research](https://bitcoincashresearch.org/t/quantum-resistant-one-time-use-lock/1197)
- Dreyzehner, J. (2025). *CHIP-2025-01 TXv5: Transaction Version 5*. [Bitcoin Cash Research](https://bitcoincashresearch.org/t/chip-2025-01-txv5-transaction-version-5/1490)

## Changelog

- **v0.3 – 2026-12-11**
    - Refactored the protocol from contract/CashTokens plumbing into a pure consensus key-migration layer (`OP_CRYPTOCOMMIT` restricted to the exact 34-byte bare P2S template, bidirectional 1-to-1 prunable `0`-satoshi `OP_CRYPTOMIGRATE`, and fixed 112-byte `migrations_db` records with `rev*.dat` reorg undo) using canonical `(commit_height, commit_txid, commit_vout)` strict-ratchet ordering processed in `(CTOR, input_index)` block order, mandatory multi-mode `sig_mode` signing (`0x00` compact raw digest, `0x01` Bitcoin Signed Message, `0x02` deterministic `virtual_prev_tx` -> `virtual_tx` for immutable hardware signers), and native reveal-relative block-height challenge windows (3 / 12 / 24–36 months) evaluated at spend time.
    - Eliminated the Path A / Path B split, CashTokens NFTs, TXID unpacking, `1-in-2-out` pre-commit shape restrictions, and challenge bonds; decoupled migration infrastructure activation from both scheme deprecation and CHIP-2026-06 (triggering uniformly on any `TRUE` `OP_*SIG` whose key is either present in `migrations_db` or deprecated, enabling immediate pre-Q-day rotation to hashed `secp256k1` keys).
    - Introduced a generalized `nVersion = 5` Merkle-root transaction extension format with domain-separated hashing (`0x00` leaves over `type || CompactSize(|payload|) || payload`, `0x01` internal nodes with `0x00..00` odd padding, `0x02` top root, constant 2-hash SPV proof for `L_0`), retaining valid legacy signatures in `scriptSig`, placing complete public-key update chains ending at a terminal key absent from `migrations_db` in `NW_migrations`, and placing per-invocation `(old_pk_hash, target_digest)` witness signatures in `W_sigs` using direct `target_digest = legacy_sighash` / `SHA256(msg)` to preserve `OP_CHECKSIG = OP_SIGHASH + OP_CHECKDATASIG` composability and cross-opcode deduplication.
    - Added strict anti-malleation rules (canonical sorting of leaves, chains, and `W_sigs` entries; non-empty leaves; minimal `CompactSize` and canonical signature encodings; mandatory consumption) and per-`(scheme, opcode)` VM-limit accounting with per-transaction signature caching and first-reference witness budget credit.
    - Added Evaluation of Alternatives comparing against CHIP-2025-01 (TXv5) detached signatures and read-only inputs, and updated title to *CHIP-2026-12: Post-Quantum Key Migration (PQKM) for Bitcoin Cash (BCH)*.
- **v0.2 – 2026-12-04**
    - Unified migration targets onto 32-byte P2SH32 (`target_p2sh32_hash`), adding Script SPHINCS+ P2SH32 and Quantumroot vault support, multi-commitment target hedging, and CHIP-2026-06 v0.2 hybrid-key compatibility.
- **v0.1 – 2026-12-04**
    - Initial CHIP draft superseding the April 2026 concept paper, introducing signature-authenticated 34-byte bare P2S pre-commitments, immutable birth-height ratchet ordering, strict Path A / Path B partitioning, and cross-chain BTC/BCH provenance analysis.

## Copyright

This document is placed in the public domain / MIT-0.
