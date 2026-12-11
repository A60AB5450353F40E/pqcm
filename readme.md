# CHIP-2026-12: Post-Quantum Key Migration (PQKM) for Bitcoin Cash (BCH)

        Title: CHIP-2026-12: Post-Quantum Key Migration (PQKM) for Bitcoin Cash (BCH)
        First Submission Date: 2026-12-04
        Owners: bitcoincashautist (ac-A60AB5450353F40E)
        Type: Technical
        Layers: Consensus
        Version: 0.3 (WIP)
        Status: Draft

[Link to discussion](https://bitcoincashresearch.org/t/chip-2026-12-post-quantum-key-migration-pqkm-for-bitcoin-cash-bch/2732)

## Summary

This proposal specifies a consensus-level key revocation, migration, and detached-witness protocol enabling Bitcoin Cash (BCH) users to securely transition funds and contracts from exposed or compromised signature schemes—including pre-quantum rotation from exposed `secp256k1` keys to fresh hashed `secp256k1` keys today, and post-quantum transition after the emergence of a Cryptographically Relevant Quantum Computer (CRQC) to schemes defined under CHIP-2026-06.

Rather than encoding migration state inside complex contract layers, this CHIP treats the transition strictly as a **consensus key-migration database** paired with a **generalized Merkle-root transaction extension**:

- **Commit (`OP_CRYPTOCOMMIT`):** Users anchor unlinkable, signature-authenticated pre-commitments on-chain today as minimal 34-byte bare P2S dust outputs (`0x20 <32-byte C> OP_CRYPTOCOMMIT`, no tokens), tracked in the UTXO set with their exact creation height `Coin::nHeight`, with mandatory multi-mode signing formats supporting software wallets, legacy message signers, and immutable hardware wallets.
- **Reveal (`OP_CRYPTOMIGRATE` -> `migrations_db`):** After infrastructure activation, spending a mature pre-commitment UTXO enforces a provably unspendable matching output (`OP_CRYPTOMIGRATE 0x20 <H(old_pk)> 0x20 <H(new_pk)>`) at the same index—carrying a modest consensus coin burn on new key insertions to prevent unprunable state bloat, and `>= 0` satoshis on overwrites—and inserts or overwrites an entry in a lightweight consensus index `migrations_db` (`H(old_pk) -> H(new_pk)`). Overwrites are permitted strictly when the revealing commitment is older under canonical `(commit_height, commit_txid, commit_vout)` ordering.
- **Spend (Generalized Merkle-Root TX Extension):** Any `nVersion = 5` transaction may place canonical all-zero dummy placeholders (`0x00 * L` or `0x00 * L || sighash_type`) in `scriptSig` and attach detached signatures in a canonical witness appendix (`W_sigs`). This supports both **plain witness detachment** for active keys (`M = 0, K = 1`) and **key migration** (`M = 1, K = 1`): whenever an `OP_CHECKSIG`, `OP_CHECKMULTISIG`, or `OP_CHECKDATASIG` invocation validates a standalone public key that is either **present in `migrations_db`** or **belongs to a deprecated scheme**, consensus resolves its terminal active key via a canonical non-witness appendix (`NW_migrations`, verifying height-based challenge windows directly against the block-start `migrations_db` snapshot) and verifies the corresponding detached signature in `W_sigs`.

Because the mechanism operates uniformly at the `OP_*SIG` layer while preserving `OP_CHECKSIG = OP_SIGHASH + OP_CHECKDATASIG` composability and legacy `scriptSig` byte-length invariants, P2PK, P2PKH, bare/P2SH multisig, stateful CashTokens covenants, and `OP_CHECKDATASIG` oracles all migrate seamlessly without requiring retention of compromised keys, and the exact same mechanism supports pre-Q-day key rotation, scheme-agnostic Phase 1 staging commitments, plain detached PQ witnesses, and arbitrary multi-hop remigrations if any future post-quantum scheme is ever broken.

## Motivation

### The Quantum Threat and Limitations of Prior Proposals

Bitcoin Cash relies on ECDSA and Schnorr signatures over the secp256k1 elliptic curve. Shor's algorithm running on a sufficiently capable CRQC recovers private keys from exposed public keys in polynomial time, threatening:

- **P2PK outputs**, where the public key is exposed in the locking bytecode from creation.
- **Reused or spent-from P2PKH outputs**, where the public key was revealed on BCH or on another chain sharing the pre-fork UTXO set (such as BTC).
- **P2S and P2SH scripts** (including multisig, covenants, and `OP_CHECKDATASIG` oracles) whose locking bytecode or prior spends expose secp256k1 public keys.

Stewart et al. (2018) proposed a commit-delay-reveal scheme allowing holders of unexposed P2PKH outputs to migrate safely after Q-day. However, commit-delay-reveal executes immediately upon reveal: if an adversary derives an exposed public key and reveals first, the legitimate owner's funds are permanently lost. Conversely, contract-level challenge workarounds require duplicating consensus state in CashTokens, break covenant introspection (`OP_TXINPUTCOUNT`, `OP_OUTPUTBYTECODE`), and fail to protect `OP_CHECKDATASIG` oracles or large multisigs.

### User Personas and Goals

- **Active users** should migrate directly to post-quantum addresses (such as CHIP-2026-06 hybrid/SPHINCS+, Script SPHINCS+ P2SH32, or Quantumroot vaults) prior to Q-day.
- **Dormant, air-gapped, or tax-sensitive holders** wish to leave legacy UTXOs untouched while anchoring cheap, unlinkable cryptographic insurance today—without needing to know which post-quantum signature scheme will ultimately be standardized—preserving ownership priority even if Q-day arrives unexpectedly.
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

The protocol operates across three lifecycle stages and three consensus primitives:

- **Pre-Activation (Immediate, upon opcode reservation):** Users publish 34-byte bare P2S dust outputs (`0x20 <32-byte C> OP_CRYPTOCOMMIT`, no tokens). Because `OP_CRYPTOCOMMIT` is a disabled/unassigned opcode pre-activation, these outputs are provably unspendable while accumulating exact immutable block age (`Coin::nHeight`) in the UTXO set.
- **Migration and Detached-Witness Activation (Pre-Q-Day, independent of CHIP-2026-06):**
    - **Reveal (`OP_CRYPTOMIGRATE`):** Spending a mature `OP_CRYPTOCOMMIT` UTXO proves knowledge of `(old_pk, secret, new_pk_hash, sig_payload)` and enforces a 1-to-1 paired prunable `OP_CRYPTOMIGRATE 0x20 <H(old_pk)> 0x20 <H(new_pk)>` output at matching index `i` (burning `>= MIN_MIGRATION_INSERT_BURN` on new key insertions and `>= 0` satoshis on overwrites), inserting or strictly-older-overwriting `migrations_db[H(old_pk)]`.
    - **Spend (Merkle-Root TX Extension):** An `nVersion = 5` transaction places compact or size-matched canonical all-zero dummies (`0x00 * L` or `0x00 * L || sighash_type`) in `scriptSig` and attaches:
        - A canonically ordered **witness appendix (`W_sigs`)** containing the detached signature(s) keyed by `(SHA256(pk), target_digest, dummy_len)`—usable both standalone for plain witness detachment (`M = 0, K = 1`) and alongside migrations (`M = 1, K = 1`).
        - When any referenced key is migrated or deprecated, a canonically ordered **non-witness migration appendix (`NW_migrations`)** mapping each migrated `SHA256(old_pk)` to its terminal active public key `terminal_pk` (verified by walking the block-start `migrations_db` snapshot and checking height-based challenge windows).
- **Scheme Deprecation (Upon Q-Day threat or scheduled phase-out):** Consensus marks standalone `secp256k1` (or any future broken scheme) as deprecated, making `migrations_db` resolution mandatory for all remaining standalone keys of that scheme.

## Deployment Roadmap

1. **Phase 1 — Opcode Reservation and Pre-Commitment Rollout (Immediate):** Reserve `OP_CRYPTOCOMMIT`, finalize and validate all commitment/signing formats (including `sig_mode = 0x02` hardware-wallet firmware compatibility), and standardize the 34-byte bare P2S commitment format (`0x20 <32-byte C> OP_CRYPTOCOMMIT`, enabled by CHIP-2024-12) so wallets, hardware signers, and cold-storage users can begin aging commitments immediately—even before CHIP-2026-06 PQ key encodings are finalized, via the **scheme-agnostic staging-key escape hatch** (Section 2).
2. **Phase 2 — Migration and Detached-Witness Activation (Pre-Q-Day, independent of CHIP-2026-06):** Activate `OP_CRYPTOCOMMIT` Reveal rules, `OP_CRYPTOMIGRATE`, `migrations_db`, the generalized `nVersion = 5` Merkle-root extension format (including plain witness detachment), and decoupled per-scheme witness verification budgets. Even before PQ signature schemes activate, holders of exposed P2PK, reused P2PKH, multisig, oracle, or immutable covenant keys can voluntarily rotate to fresh hashed `secp256k1` keys (`SHA256(new_pk)`) for 128-bit quantum preimage shielding, mature challenge windows with zero liquidity freeze, and live-test the full protocol on mainnet.
3. **Phase 3 — Stateless PQ Registry (CHIP-2026-06):** Activate generic `OP_*SIG` dispatch with FIPS 205 SLH-DSA / SPHINCS+ (`secp256k1 + SPHINCS+` hybrid) so users can target conservative post-quantum `new_pk` keys in new or chained pre-commitments and detach large PQ signatures cleanly via `W_sigs`. (Phases 2 and 3 may activate in either order or concurrently.)
4. **Phase 4 — Scheme Deprecation (Pre-Q-Day Scheduled or Emergency Upgrade):** Mark standalone `secp256k1` as deprecated, requiring `migrations_db` resolution for all remaining standalone `secp256k1` spends (with a recommended 12+ month notice period where feasible; may be bundled with Phase 2 in an emergency Q-day fork).
5. **Phase 5 — Future Agility:** Add lighter stateless schemes to the CHIP-2026-06 registry as cryptanalysis matures; users retain `OP_CRYPTOCOMMIT` and multi-hop `migrations_db` chains as permanent insurance against any future cryptographic break.

## Technical Specification

### 1. Reserved Opcodes

This CHIP reserves two opcodes from the disabled/unassigned opcode space (explicitly **not** `OP_NOP4`–`OP_NOP10`, which are spendable by miners prior to activation):

- `OP_CRYPTOCOMMIT` (opcode byte `TBD_1`): Consensus-invalid to execute prior to protocol activation. Under CHIP-2024-12 (P2S), 34-byte outputs of the form `0x20 <32-byte C> OP_CRYPTOCOMMIT` are standard to relay and mine immediately, and because they do not begin with `OP_RETURN`, full nodes insert them into the UTXO set with their exact creation height `Coin::nHeight`.
- `OP_CRYPTOMIGRATE` (opcode byte `TBD_2`): Provably unspendable output marker placed at byte 0 (`script.size() > 0 && script[0] == OP_CRYPTOMIGRATE`, identical to `OP_RETURN` for $O(1)$ UTXO-set pruning: never inserted into the UTXO set, and immediately fails script execution if ever encountered in any position). Used solely to commit revealed key-migration transitions into the block stream and indexers. Both `IsUnspendable()` pruning and bidirectional 1-to-1 enforcement for `OP_CRYPTOMIGRATE` activate strictly at the Phase 2 activation height (not retroactively); indexers and watchtowers MUST ignore any `TBD_2` outputs mined prior to Phase 2 activation.

### 2. Commitment Construction and Pre-Commit Output (Pre-Activation)

All variable-length integers in this specification use Bitcoin's canonical minimal `CompactSize` encoding, and `varbytes(x)` denotes `CompactSize(|x|) || x`.

Let `old_pk` be the exact serialized public key bytes being protected:

- For legacy `secp256k1`: the exact `STRICTENC` 33-byte compressed (`0x02`/`0x03`) or 65-byte uncompressed (`0x04`) public key as used in the locking/unlocking script (removing ambiguity between 2009–2012 uncompressed P2PK keys and modern compressed P2PKH keys).
- For CHIP-2026-06 schemes (in future remigrations): the exact scheme-prefixed public key byte string.

Let `new_pk` be a public key belonging to any active, non-deprecated signature scheme—either a fresh unexposed `secp256k1` key (for pre-deprecation rotation, 128-bit SHA-256 quantum shielding, or Phase 1 scheme-agnostic staging) or an active CHIP-2026-06 stateless PQ or hybrid key—with `SHA256(new_pk) != SHA256(old_pk)`, and let:

$$
\text{old\_pk\_hash} = \text{SHA256}(\text{old\_pk})
$$

$$
\text{new\_pk\_hash} = \text{SHA256}(\text{new\_pk})
$$

**Scheme-Agnostic Staging-Key Escape Hatch (Phase 1 Readiness):** Cold-storage holders do **not** need finalized CHIP-2026-06 PQ key encodings to obtain full, future-proof quantum insurance in Phase 1. A holder can pre-commit `old_pk -> SHA256(staging_secp256k1_pk)` today using a brand-new, never-exposed `secp256k1` key. Even if Q-day arrives after Phase 4 deprecates standalone `secp256k1` and before the holder ever creates a PQ commitment:

1. They reveal hop 1 (`old_pk -> SHA256(staging_secp256k1_pk)`), winning the birth-height ratchet against any QCA while `staging_secp256k1_pk` stays hidden behind SHA-256 (128-bit Grover security).
2. Because `OP_CRYPTOCOMMIT` is explicitly exempt from Phase 4 scheme deprecation, they immediately commit `staging_secp256k1_pk -> SHA256(pq_pk)` under whichever PQ scheme is active post-Q-day, wait `MATURITY_FLOOR = 100` blocks, and reveal hop 2.
3. Both hops mature nearly concurrently (separated by just 100 blocks), and the holder spends cleanly via the 2-hop chain `old_pk -> staging_secp256k1_pk -> pq_pk`.

Let `secret` be a 32-byte high-entropy secret known only to the owner. For HD wallets, `secret` SHOULD be derived deterministically from the master seed or a dedicated hardened derivation path (never from a non-hardened `xpriv` concatenated with a child private key, which would allow `xpriv` recovery if `xpub` leaks and the child key is quantum-cracked). Signing MUST use deterministic nonce generation (e.g., RFC 6979 for ECDSA/Schnorr) so commitments remain seed-recoverable without separate backup state.

To prevent **pre-quantum commitment squatting** (where an adversary scrapes exposed public keys before Q-day and pre-commits dust to accumulate fake pre-quantum age), the commitment MUST embed a signature payload `sig_payload = sig_mode || sigma` created by `old_sk` at commitment time, where `sig_mode` is a mandatory 1-byte consensus mode selector:

$$
m = \text{SHA256}(\text{"BCH-CRYPTO-MIGRATE-v1"} \parallel \text{varbytes}(\text{old\_pk}) \parallel \text{secret} \parallel \text{new\_pk\_hash})
$$

$$
\text{sig\_payload} = \text{sig\_mode} \parallel \sigma
$$

$$
C = \text{SHA256}(\text{"BCH-CRYPTO-COMMIT-v1"} \parallel \text{varbytes}(\text{old\_pk}) \parallel \text{secret} \parallel \text{new\_pk\_hash} \parallel \text{varbytes}(\text{sig\_payload}))
$$

Because `C` cryptographically pins the exact byte string `sig_payload`, third parties cannot malleate `sig_payload` at reveal time. Consequently, `OP_CRYPTOCOMMIT` relaxes `LOW_S` enforcement on ECDSA signatures (while still requiring structurally valid BIP-66 DER signatures for `0x00`/`0x02` and valid curve scalars $r, s \in [1, n - 1]$ for `0x01`), eliminating the risk that legacy hardware signers or message-signing tools emitting high-S signatures during Phase 1 produce unspendable commitments. *(Implementer note: ECDSA signers producing `sig_mode = 0x00` or `0x02` signatures SHOULD verify that a DER signature does not land on length 64—or 65 with `0x41`—which consensus parses as Schnorr; though probability is $\sim 2^{-48}$, checking length at commit time guarantees correctness.)*

Full nodes MUST enforce all three consensus `sig_mode` formats (unrecognized `sig_mode` bytes—or `sig_mode` `0x01`/`0x02` paired with a non-`secp256k1` `old_pk`—are consensus-invalid):

| sig_mode | Target Signer Class | Signed Digest and Encoding of sigma |
| --- | --- | --- |
| 0x00 | Software wallets and PQ remigrations (compact) | Raw-digest signature directly over 32-byte m with no extra SHA-256 and no trailing sighash byte (for secp256k1: 64-byte Schnorr if len == 64, else BIP-66 strict DER ECDSA with high-S permitted; for CHIP-2026-06: scheme 32-byte digest verifier) |
| 0x01 | Legacy hardware wallets with signmessage (secp256k1 only) | 65-byte recoverable ECDSA signature (header, r, s; r, s in [1, n - 1], high-S permitted) over HASH256(0x18, "Bitcoin Signed Message:\n", 0x56, "BCH-CRYPTO-MIGRATE-v1:", lowercase_hex(m)); header MUST be 27..30 for 65-byte uncompressed old_pk or 31..34 for 33-byte compressed old_pk (SegWit headers 35..42 rejected); recovered pubkey MUST equal old_pk |
| 0x02 | Immutable TX-only hardware wallets and HSMs (secp256k1 only) | Standard OP_CHECKSIG signature with trailing 0x41 (SIGHASH_ALL + SIGHASH_FORKID) byte (65-byte Schnorr + 0x41 if len == 65, else BIP-66 strict DER ECDSA with high-S permitted + 0x41) over the BIP-143 sighash of deterministic virtual_tx spending virtual_prev_tx |

**Deterministic Virtual Transaction Construction (`sig_mode = 0x02`):** Because hardware signers typically verify `HASH256(prev_tx) == input.prev_txid` to authenticate the spent input value, `sig_mode = 0x02` defines a deterministic, provably unmineable two-transaction pair reconstructed at Reveal time from `(old_pk, secret, new_pk_hash)` with zero extra on-chain data:

- **`virtual_prev_tx`:** `nVersion = 1` (`0x01000000`), 1 input with `prev_txid = 0x00..00` (32 zero bytes), `prev_vout = 0x00000000` (not `0xffffffff`, making it consensus-invalid as both a regular transaction and a coinbase transaction so it can never exist on BCH or BTC), `scriptSig = 0x35 || "BCH-CRYPTO-MIGRATE-v1" || secret` (a 54-byte push-only script consisting of push opcode `0x35` followed by the 21-byte domain string and 32-byte `secret`, serialized with `CompactSize` `0x36`), `nSequence = 0xffffffff`; 1 output with `value = 1000` satoshis (`uint64 LE`) and `scriptPubKey = P2PKH(old_pk)` (`OP_DUP OP_HASH160 0x14 <HASH160(old_pk)> OP_EQUALVERIFY OP_CHECKSIG`); `nLockTime = 0`.
- **`virtual_tx`:** `nVersion = 1`, 1 input spending `HASH256(virtual_prev_tx):0` with `nSequence = 0xffffffff`; 1 output with `value = 0` satoshis and `scriptPubKey = OP_RETURN 0x20 <new_pk_hash>`; `nLockTime = 0`. Signed using BIP-143 `SIGHASH_ALL | SIGHASH_FORKID` (`0x41`), `scriptCode = P2PKH(old_pk)`, and `value = 1000` satoshis. (Using `P2PKH(old_pk)` works for hardware signers protecting either P2PK or P2PKH keys.)
- **Pre-Phase-1 hardware-firmware freeze requirement:** Because users begin anchoring `OP_CRYPTOCOMMIT` outputs in Phase 1, the exact `virtual_prev_tx`/`virtual_tx` template MUST be validated on target legacy hardware wallets and frozen **prior to Phase 1 opcode reservation**. Because many legacy firmwares reject `100%`-fee transactions or sole `0`-satoshi `OP_RETURN` outputs, firmware validation SHOULD prioritize testing—and, if rejections are observed, freeze directly onto—a deterministic two-output P2PKH template (a `20,300`-satoshi `virtual_prev_tx` output paying two `10,000`-satoshi P2PKH outputs encoding `new_pk_hash[0..19]` and `new_pk_hash[20..31] || 0x00 * 8`, yielding a standard ~1.5% / 300-satoshi fee).

**Pre-Commitment Output Rules:** Any transaction may create one or more pre-commitment outputs at any output index. A valid pre-commitment UTXO MUST carry:

- **No CashTokens** (`token_data == none`), and
- The exact 34-byte bare P2S locking bytecode:

```text
0x20 <32-byte C> OP_CRYPTOCOMMIT
```

At BCH's standard 1 sat/byte dust formula ($3 \times (\text{output\_size} + 148)$), a 34-byte bare P2S output (43 serialized bytes) requires `>= 573` satoshis under relay policy, while consensus permits any `value >= 0`. **Wallets MUST fund `OP_CRYPTOCOMMIT` outputs strictly at minimal dust (~573–1,000 satoshis) and treat the entire commitment UTXO value as forfeited to miner fees at reveal time**—never overfunding the commitment UTXO expecting change back, because `sig_payload` does not bind reveal-transaction change outputs (see Section 4). Extra reveal fees or new-insertion burns are paid via a separate signed input at an index other than `i`. No restrictions are imposed on the pre-commitment transaction's input count, output count, or other outputs. Wallets MUST NOT fund a pre-commitment output by spending from the unexposed P2PKH key being protected, as doing so would expose `old_pk` and compromise commitment unlinkability. Because every commitment is independent and unlinkable, holders MAY anchor multiple pre-commitments for the same `old_pk` targeting different future schemes over time and later reveal whichever target they prefer (noting that once an older commitment is revealed, younger unrevealed hedges for the same `old_pk` can no longer overwrite it; transitioning to another target afterward uses a chained `pk_1 -> pk_2` migration).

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

comparing `commit_height` ascending, then `commit_txid` ascending in standard BCH CTOR / RPC display hex order (interpreting the 32-byte internal/wire hash as a little-endian unsigned 256-bit integer, i.e., `arith_uint256` / byte 31 down to byte 0), then `commit_vout` ascending.

**Block-Start Snapshot Semantics:** To preserve full parallel block validation without introducing hidden cross-transaction dependencies outside the UTXO graph, all `OP_*SIG` validations and `NW_migrations` lookups in block `H` read `migrations_db` strictly as of the **block-start snapshot** (the state at the end of block `H - 1`). All `OP_CRYPTOCOMMIT` reveals in block `H` are validated against that same block-start snapshot and applied to produce the post-block-`H` `migrations_db` state.

### 4. Reveal Phase (`OP_CRYPTOCOMMIT` -> `OP_CRYPTOMIGRATE`)

After infrastructure activation, `OP_CRYPTOCOMMIT` and `OP_CRYPTOMIGRATE` are locked to exact locking and unlocking script shapes (analogous to P2SH template enforcement). `OP_CRYPTOCOMMIT` reveal inputs are permitted in `nVersion = 1`, `2`, and `5` transactions (combining reveals and migrated spends in the same `nVersion = 5` transaction introduces no ordering dependency because spends read the `H - 1` snapshot while reveals update post-block `H`):

- Executing `OP_CRYPTOCOMMIT` in **any** context other than an input whose UTXO locking bytecode is the exact 34-byte bare P2S template (`0x20 <32-byte C> OP_CRYPTOCOMMIT`, with `token_data == none`) is **consensus-invalid** (forbidding P2SH-wrapped or multi-opcode scripts).
- `OP_CRYPTOCOMMIT` is **explicitly exempt** from Phase 4 scheme deprecation and `migrations_db` triggers: it always verifies `sig_payload` directly against `old_pk` so holders of deprecated, staging, or previously rotated keys can always execute older-commitment overwrites or chained remigrations.

Spending a valid `OP_CRYPTOCOMMIT` UTXO at input index `i` (with prevout `(commit_txid, commit_vout)` and UTXO birth height `commit_height = inputs[i].utxo.nHeight`) is valid if and only if all of the following hold:

1. **Maturity Check (Reorg Safety):** The pre-commitment UTXO MUST have at least `MATURITY_FLOOR = 100` confirmations (`uint64(current_block_height) >= uint64(commit_height) + 100`), matching Bitcoin Cash coinbase maturity rules.
2. **Exact Unlocking Shape and Commitment Preimage Check:** The unlocking script MUST be push-only and push **exactly 4 stack items** `(old_pk, secret, new_pk_hash, sig_payload)` with `secret.length == 32`, `new_pk_hash.length == 32`, `sig_payload.length >= 1`, and **`new_pk_hash != SHA256(old_pk)`** (preventing self-loop bricking). The locking script then pushes `C` and executes `OP_CRYPTOCOMMIT` (stack top-to-bottom: `[C, sig_payload, new_pk_hash, secret, old_pk]`). `OP_CRYPTOCOMMIT` pops all 5 items, recomputes `C`, verifies `C == committed_C`, and pushes `TRUE` (`0x01`) upon success so `CLEANSTACK` is satisfied.
3. **Signature Verification and VM Accounting:** Recompute the mode-appropriate digest (`m` for `0x00`, the Bitcoin Signed Message `HASH256` digest of `m` for `0x01`, or the BIP-143 sighash of `virtual_tx` for `0x02`) and verify `sig_payload = sig_mode || sigma` under `old_pk` according to Section 2 (`0x00`, `0x01`, or `0x02`), dispatching `old_pk` between `STRICTENC` `secp256k1` keys (33-byte `0x02`/`0x03` or 65-byte `0x04`) and registered CHIP-2026-06 scheme-prefixed keys (whether active or deprecated; unrecognized `old_pk` encodings are consensus-invalid). Under BCH VM Limits (CHIP-2021-05), `OP_CRYPTOCOMMIT` charges exact `hashDigestIterations` for all SHA-256/HASH256 rounds it computes (including `SHA256(old_pk)`, `m`, `C`, the signed-message digest under `0x01`, or the `virtual_prev_tx`/`virtual_tx` HASH256 and BIP-143 sighash rounds under `0x02`), base opcode cost, and per-scheme `sigChecks` weight.
4. **Strict Bidirectional 1-to-1 Prunable Output Enforcement and Anti-State-Bloat Burn:**
    - Every `OP_CRYPTOCOMMIT` input at index `i` MUST satisfy `i < vout.size()` and have a matching output at `outputs[i]` with **no CashTokens**, exact 67-byte provably unspendable locking bytecode:

        ```text
        OP_CRYPTOMIGRATE 0x20 <32-byte SHA256(old_pk)> 0x20 <32-byte new_pk_hash>
        ```

        and satoshi value satisfying:
        - **New insertion** (`SHA256(old_pk)` absent from the `H - 1` `migrations_db` snapshot): `outputs[i].value >= MIN_MIGRATION_INSERT_BURN` (suggested `10000` satoshis / `0.0001` BCH, finalized prior to lock-in). Because `migrations_db` records are permanently unprunable, requiring a modest coin burn on new insertions imposes an unbypassable economic floor on state growth—even for a malicious miner who reclaims their own transaction fees (e.g., 1 GB of `migrations_db` spam costs ~950 BCH permanently destroyed at `10000` sats/entry)—while keeping Phase 1 pre-commitments at minimal dust (~573–1,000 satoshis).
        - **Strictly older overwrite** (`SHA256(old_pk)` already present in the `H - 1` `migrations_db` snapshot): `outputs[i].value >= 0` satoshis. Because overwrites update an existing 112-byte record without growing `migrations_db`, defending against a QCA claim incurs zero burn cost.
    - Conversely, **any transaction output at index `j` with `scriptPubKey.size() > 0 && scriptPubKey[0] == OP_CRYPTOMIGRATE` is consensus-invalid unless `j < vin.size()` and `inputs[j]` is a valid `OP_CRYPTOCOMMIT` reveal input producing that exact 67-byte output.** Placing `OP_CRYPTOMIGRATE` at byte 0 gives $O(1)$ UTXO-pruning detection (`IsUnspendable()`), guarantees every `OP_CRYPTOMIGRATE` output in the block stream corresponds to a genuine `migrations_db` state transition, and eliminates forged reveal-alarm spam against watchtowers and indexers.
    - **Funding extra reveal fees / insertion burns safely:** Because `sig_payload` commits only to `(old_pk, secret, new_pk_hash)` and not to change outputs, wallets MUST NOT overfund an `OP_CRYPTOCOMMIT` UTXO expecting change back at reveal time (any third party or miner could copy `inputs[i]` and `outputs[i]`, strip the change output, and pocket the excess). Instead, keep `OP_CRYPTOCOMMIT` at ~573–1,000 satoshis and attach a separate signed input at index $k \neq i$ (whose `SIGHASH_ALL` signature protects its own change output) to fund `MIN_MIGRATION_INSERT_BURN` and transaction fees. If a third party front-runs the reveal using only `inputs[i]`, the user's migration still executes identically, the separate fee-paying UTXO stays unspent, and for new insertions the front-runner would even have to pay `MIN_MIGRATION_INSERT_BURN` out of pocket.
5. **Strict Ratchet Update and Block-Level Uniqueness (`migrations_db`):**
    - Against the block-start (`H - 1`) `migrations_db` snapshot:
        - If `SHA256(old_pk)` is **not** present: insert the record with `first_reveal_height = last_reveal_height = current_block_height`.
        - If `SHA256(old_pk)` **is** present as existing record $E$: the reveal is **consensus-invalid** unless `(commit_height, commit_txid, commit_vout) < (E.commit_height, E.commit_txid, E.commit_vout)`. If strictly older, overwrite `new_pk_hash`, `commit_height`, `commit_txid`, `commit_vout`, preserve `first_reveal_height`, and set `last_reveal_height = current_block_height`.
    - **At most one reveal per `SHA256(old_pk)` per block:** A block (or single transaction) containing two or more `OP_CRYPTOCOMMIT` reveals targeting the same `SHA256(old_pk)` is **consensus-invalid**. This makes the post-block `migrations_db` write pass completely order-independent (identical to UTXO double-spend conflict detection), eliminates TXID-ordering surprises for block builders, and limits `rev*.dat` undo storage to at most one previous state per modified key per block.
    - **Mempool policy (unpinnable $O(1)$ replacement):** Under standard relay policy, full nodes SHOULD prohibit unconfirmed descendants (`max_descendants = 0`) on any mempool transaction containing an `OP_CRYPTOCOMMIT` input, treat competing unconfirmed reveals for the same `SHA256(old_pk)` as conflicts, and allow a strictly older commitment to replace a younger unconfirmed reveal in $O(1)$ at standard minimum relay fee—disregarding higher fees on the younger reveal. Prohibiting unconfirmed descendants off reveal change outputs eliminates both CPFP pinning and bounded-eviction-cap pinning (BIP-125 Rule 5 style attacks) with zero eviction DoS surface.

### 5. Height-Based Challenge Windows (Evaluated Natively at Spend Time)

Challenge windows require no separate challenge contracts or UTXO movement. All challenge-window arithmetic MUST use **unsigned 64-bit integer arithmetic (`uint64`)** to prevent signed 32-bit overflow. For a UTXO created in an earlier block, `utxo_height = Coin::nHeight`; for a same-block parent UTXO (or unconfirmed mempool parent), `utxo_height = current_block_height` (or `tip_height + 1` in mempool validation, never raw `MEMPOOL_HEIGHT`).

Whenever a spend at block height `H_spend` relies on a `migrations_db` record $M$ (from the `H_spend - 1` snapshot) while validating an input UTXO with creation height `utxo_height`, consensus enforces two block-height maturity inequalities:

$$
H_{\text{spend}} \ge M.\text{first\_reveal\_height} + W(\text{utxo\_height},\ M.\text{first\_reveal\_height})
$$

$$
H_{\text{spend}} \ge M.\text{last\_reveal\_height} + W_{\text{reset}}
$$

where $W_{\text{reset}}$ (e.g., `4320`–`12960` blocks, ~1–3 months, constrained to $W_{\text{reset}} \le W_{\text{recent}}$ so it never extends unchallenged initial reveals where `first_reveal_height == last_reveal_height`) guarantees reaction time after any contention overwrite without allowing burst-stackable window extensions, and $W$ scales with the target UTXO's age at the time of initial reveal to establish a first-in-last-out (FILO) throttle that remains accurate across all future remigrations:

| Target UTXO Age Class | Creation Height Condition (uint64) | Suggested Initial Window W | Rationale |
| --- | --- | --- | --- |
| Ancient (2009-2012) | utxo_height <= 214000 | 105120-157680 blocks (~24-36 months) | Deep cold storage or inheritance recovery |
| Dormant (>2 years old at reveal) | utxo_height > 214000 and M.first_reveal_height >= 105120 and utxo_height <= M.first_reveal_height - 105120 | 52560 blocks (~12 months) | Inactive holders need substantial reaction time across any future remigration |
| Recently active | All other UTXOs (including post-reveal UTXOs) | 12960 blocks (~3 months) | Active holders monitor alerts promptly |

Because `M.first_reveal_height` is immutable once the initial reveal confirms, delaying a reveal can never shorten a UTXO's challenge window, and UTXOs created *after* a mature migration incur zero additional delay. Exact height thresholds and window constants (including `W_reset`) are configurable prior to consensus lock-in. Timelocked UTXOs (`CLTV`/`CSV`) remain protected for their entire remaining timelock duration because an owner can overwrite `migrations_db` at any time before the timelock expires.

### 6. Generalized Merkle-Root Transaction Extension Format (`nVersion = 5`)

Because historical transactions with `nVersion = 3` and `nVersion = 4` exist on-chain prior to BCH's `1 <= nVersion <= 2` consensus enforcement, this CHIP uses `nVersion = 5` (4-byte little-endian `0x05000000`)—the first historically unused transaction version, providing context-free parsing—to activate a generalized transaction extension format. BIP-68 relative lock-time (`CSV`) rules continue to apply to `nVersion = 5` transactions (since `nVersion >= 2`), and `nVersion = 5` is consensus-invalid on coinbase transactions.

An `nVersion = 5` transaction serializes the standard legacy body verbatim followed by typed non-witness and witness extension leaves (with canonical minimal `CompactSize` encoding required for all counts and byte lengths):

```text
[Legacy Body: nVersion (5) | vin | vout | nLockTime]
[Non-Witness Leaf Count: CompactSize M]
[Non-Witness Leaves: NW_1 .. NW_M]   // each leaf X encoded as: type (1B) || varbytes(payload)
[Witness Leaf Count: CompactSize K]
[Witness Leaves: W_1 .. W_K]         // each leaf X encoded as: type (1B) || varbytes(payload)
```

To eliminate dual encodings, an `nVersion = 5` transaction with `M == 0 && K == 0` is consensus-invalid (extensionless transactions MUST continue using `nVersion = 1` or `2`). Valid combinations defined by this CHIP are:

- **`M = 0, K = 1` (`W_sigs` only):** Plain witness detachment for active, non-migrated keys (no `migrations_db` interaction).
- **`M = 1, K = 1` (`NW_migrations` + `W_sigs`):** Migrated key spends (optionally mixed in the same transaction with plain-detached and/or inline active keys).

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
- **Constant-size $O(1)$ SPV and hardware-wallet proof for legacy body:** $L_0$ is always at fixed depth 2 below `TXID` (verified using just the 64-byte sibling pair `(appendix_nw_root, witness_root)`), regardless of $M$, $K$, or multi-kilobyte PQ signature sizes.
- **Clean witness separation:** `non_witness_root` and `witness_root` cleanly separate non-witness state extensions from trailing witness signatures, supporting 1-round multi-party signing and partial sighash modes.
- **Existing transaction size limits and 1:1 byte weight:** BCH's consensus `MAX_TX_SIZE` is already `1,000,000` bytes (and relay `MAX_STANDARD_TX_SIZE` is `100,000` bytes)—the real bottleneck for large PQ signatures and multisigs was `MAX_SCRIPT_SIZE` / `MAX_SCRIPT_ELEMENT_SIZE` (`10,000` bytes) in `scriptSig`. Detaching PQ signatures into `W_sigs` with `L = 1` dummies already fits ~10-of-15 FIPS 205 SPHINCS+ multisigs inside BCH's existing `100,000`-byte standard transaction limit without raising `MAX_TX_SIZE`. Consensus deserialization caps bound total transaction size (`<= MAX_TX_SIZE`), leaf/entry counts, per-field `pk`/`sig` lengths, and `1 <= dummy_len <= MAX_SCRIPT_ELEMENT_SIZE` to prevent parse-time allocation DoS or `uint32` truncation. All serialized `nVersion = 5` bytes count 1:1 toward block size, ABLA, and fee density (no witness discount).

**Defined Appendix Leaf Types:** This CHIP defines two initial leaf types (remaining type bytes are reserved for future extensions):

1. **Non-Witness Leaf `type = 0x01` (`NW_migrations`):** Contains a non-empty list of migrated-key resolutions (`entry_count >= 1`). Because every intermediate hash in a multi-hop chain is already stored in `migrations_db` and was signature-verified at reveal time, `NW_migrations` omits `pk_0` and all intermediate public keys (`pk_1 .. pk_{k-1}`), carrying only the starting hash and terminal public key:

```text
entry_count (CompactSize, >= 1)
for each entry:
    old_pk_hash (32 bytes)    // SHA256(old_pk)
    terminal_pk (varbytes)    // terminal active non-deprecated public key (absent from migrations_db)
```

2. **Witness Leaf `type = 0x02` (`W_sigs`):** Contains a non-empty list of detached witness signatures (`sig_count >= 1`) keyed by `(pk_hash, target_digest, dummy_len)`:

```text
sig_count (CompactSize, >= 1)
for each entry:
    pk_hash (32 bytes)        // SHA256(pk): old_pk if migrated, or active pk if plain-detached
    target_digest (32 bytes)  // legacy_sighash (OP_CHECKSIG/MULTISIG) or SHA256(msg) (OP_CHECKDATASIG)
    dummy_len (CompactSize)   // 1 <= L <= MAX_SCRIPT_ELEMENT_SIZE: zero-byte count in scriptSig dummy (excluding sighash_type)
    sig (varbytes)            // canonical signature by terminal_pk (migrated) or pk (plain-detached)
```

**Consensus Anti-Malleation Rules (Canonical Ordering, Non-Emptiness, and Mandatory Consumption):**

- Every leaf type present MUST be recognized by consensus.
- `NW_1 .. NW_M` MUST be sorted strictly ascending by 1-byte `type` (implicitly forbidding duplicate types), and `W_1 .. W_K` MUST be sorted strictly ascending by 1-byte `type`.
- All 32-byte hash comparisons inside `NW_migrations` and `W_sigs` MUST use **raw unsigned lexicographical byte order (`memcmp`, byte 0 to byte 31)**, distinct from reverse-byte CTOR display ordering used for `commit_txid`.
- If `NW_migrations` is present: `entry_count >= 1`, entries MUST be sorted strictly ascending by `old_pk_hash` (byte 0 to byte 31, implicitly forbidding duplicates), and every entry MUST be referenced by at least one `TRUE` migrated/deprecated `OP_*SIG` evaluation.
- If `W_sigs` is present: `sig_count >= 1`, entries MUST be sorted strictly ascending by `(pk_hash, target_digest, dummy_len)` (comparing `pk_hash` byte 0..31, then `target_digest` byte 0..31, then `dummy_len` as an unsigned integer, implicitly forbidding duplicates), every `dummy_len` MUST satisfy `1 <= dummy_len <= MAX_SCRIPT_ELEMENT_SIZE`, every `sig` MUST use its scheme's canonical non-malleable encoding (e.g., 64-byte Schnorr or `LOW_S` `STRICTENC` DER ECDSA for `secp256k1`, or canonical CHIP-2026-06 encoding), and every entry MUST be referenced by at least one `TRUE` detached `OP_*SIG` evaluation.
- All `CompactSize` integers MUST be minimally encoded, and no trailing bytes may remain after parsing `NW_migrations`, `W_sigs`, or the transaction itself.

Because canonical dummy placeholders in `scriptSig` contain zero secret or variable entropy (their exact length `dummy_len` is committed inside `w_digest`), and every byte of `NW_migrations` is uniquely determined by `(Legacy Body, migrations_db)` at spend time, these rules eliminate **all** third-party `TXID` malleation vectors—including post-Q-day `scriptSig` malleation by a QCA holding `old_sk`, inline-to-detached conversion, and leaf/entry reordering or padding.

### 7. Canonical Dummies, Plain Witness Detach, and Migrated `OP_*SIG` Verification

**Trigger Condition and Hybrid Compatibility:** Migration enforcement triggers whenever a standalone public key `pk` is **either**:

1. **Present in the `H - 1` `migrations_db` snapshot** (`SHA256(pk)` exists in `migrations_db`—enabling voluntary pre-deprecation key rotation and quantum shielding to hashed `secp256k1` or PQ keys), **or**
2. **Belongs to a deprecated signature scheme** (once consensus marks standalone `secp256k1` or any future scheme as deprecated).

Under CHIP-2026-06 v0.2, compound hybrid keys (such as `secp256k1 + SLH-DSA / SPHINCS+`) enforce AND semantics and remain quantum-secure while their PQ leg is active; accordingly, hybrid keys with an active PQ leg are **not** triggered by standalone `secp256k1` deprecation (though they may still be voluntarily rotated via `migrations_db`, or have their large signatures plain-detached in `W_sigs`).

**Canonical Dummy Placeholder Format (`nVersion = 5`):** Instead of retaining and dual-signing with a compromised or retired `old_sk`, `nVersion = 5` transactions supply a **canonical all-zero dummy** in `scriptSig` for every migrated or plain-detached signature check:

- **For `OP_CHECKDATASIG(VERIFY)`:** `sig_bytes = 0x00 * L` (exact length `L`).
- **For `OP_CHECKSIG(VERIFY)` and `OP_CHECKMULTISIG(VERIFY)`:** `sig_bytes = 0x00 * L || sighash_type` (exact length `L + 1`, where `sighash_type` MUST satisfy standard BCH `CheckSigHashEncoding`, including `SIGHASH_FORKID` and valid CashTokens / `SIGHASH_UTXOS` flags). **Precedence rule:** Whenever `sig_bytes` is a candidate all-zero dummy (`sig_bytes.length >= 2` and `sig_bytes[0..L-1]` are all `0x00`), `CheckSigHashEncoding(sighash_type)` runs *first*—before checking whether `L` falls inside the currently probed pubkey's allowed range—so an invalid trailing `sighash_type` always immediately aborts with `SCRIPT_ERR_SIG_HASHTYPE` rather than advancing keys in `OP_CHECKMULTISIG`.

For a public key `pk` of scheme $S$, the zero-byte count `L = dummy_len` MUST satisfy:

$$
L = 1 \quad \lor \quad \text{min\_sig\_len}(S) \le L \le \min\big(\text{max\_sig\_len}(S),\ \text{MAX\_SCRIPT\_ELEMENT\_SIZE}\big)
$$

Specifically:

- **`L = 1` (compact detached sentinel):** `0x00` (1 byte, canonically pushed as `0x01 0x00` under `MINIMALDATA`) for `OP_CHECKDATASIG` and `0x00 || sighash_type` (2 bytes, pushed as `0x02 0x00 <sighash_type>`) for `OP_CHECKSIG`/`OP_CHECKMULTISIG`. Compatible with covenants that split off the trailing `sighash_type` byte (`DUP SIZE 1 SUB SPLIT`), and allows 17–50 kB PQ spends (`SLH-DSA-128f/192/256`) to execute with 2-byte `scriptSig` elements without raising `MAX_SCRIPT_ELEMENT_SIZE`.
- **Scheme valid signature range (covenant `OP_SIZE` compatibility):** For `secp256k1` under BCH `LOW_S` rules, `8 <= L <= 71` (covering minimal DER ECDSA and 64-byte Schnorr; in both Schnorr `checkbits` `OP_CHECKMULTISIG` and legacy ECDSA `OP_CHECKMULTISIG`, canonical dummy detection runs *before* Schnorr/ECDSA length checks so any valid canonical dummy—including `L = 1` and `L = 64`—is accepted cleanly). For CHIP-2026-06 schemes, the scheme's valid signature length range (excluding sighash byte), capped at `MAX_SCRIPT_ELEMENT_SIZE`.
- Because `L` never exceeds a valid inline signature of `pk`'s scheme, detaching a signature can never inflate legacy `scriptSig` VM-limit budgets, and all-zero bytes are disjoint from valid DER ECDSA, Schnorr, and CHIP-2026-06 signatures. The empty byte string `""` (`L = 0`) remains the standard `FALSE` / `NULLFAIL` sentinel.

**Domain-Separated Witness Digest and Composability (`W_sigs`):** For every detached signature check (migrated or plain-detached), compute `target_digest` directly:

- **For `OP_CHECKSIG` / `OP_CHECKMULTISIG`:** `target_digest = legacy_sighash`—the exact 32-byte `HASH256(preimage)` BIP-143 sighash digest for this legacy check using the transaction's actual `nVersion = 5` (`0x05000000`) in the BIP-143 preimage (along with outpoint, `scriptCode` / `OP_CODESEPARATOR`, value, CashTokens / `SIGHASH_UTXOS` commitments when set, `nSequence`, and `sighash_type`, without `scriptSig`).
- **For `OP_CHECKDATASIG`:** `target_digest = SHA256(msg)`, where `msg` is the exact message bytes passed to `OP_CHECKDATASIG`.

Then compute the domain-separated 32-byte witness signing digest:

$$
\text{w\_digest} = \text{SHA256}(\text{"BCH-WITNESS-SIG-v1"} \parallel \text{pk\_hash} \parallel \text{target\_digest} \parallel \text{uint32\_le}(\text{dummy\_len}))
$$

and verify `sig` under the verifying key (`terminal_pk` if migrated, or `pk` if plain-detached) **directly over the raw 32-byte `w_digest` with no extra SHA-256 pre-hash** and no trailing sighash byte (for `secp256k1`: 64-byte Schnorr if `sig.length == 64`, else `LOW_S` `STRICTENC` DER ECDSA; for CHIP-2026-06: the scheme's 32-byte pre-hashed digest verifier).

This construction yields four key properties:

- **Zero cross-mode malleation and cross-key replay:** Binding `"BCH-WITNESS-SIG-v1"`, `pk_hash`, and `dummy_len` prevents converting inline `scriptSig` signatures to/from `W_sigs`, prevents altering `dummy_len`, and prevents replaying a signature issued for `old_pk_A` against `old_pk_B` when both migrated to the same `terminal_pk`.
- **Cross-opcode deduplication (`OP_CHECKSIG = OP_SIGHASH + OP_CHECKDATASIG`):** Because `dummy_len` excludes `sighash_type`, a preimage-extraction covenant passing `0x00 * 64` to `OP_CHECKDATASIG` (over `SHA256(preimage)`) and `0x00 * 64 || 0x41` to `OP_CHECKSIG` produces the identical `(pk_hash, legacy_sighash, 64)` key and shares a single `W_sigs` signature. Repeated oracle checks `(pk, msg)` across inputs likewise deduplicate to one `W_sigs` entry.
- **Transaction-independent oracles:** Off-chain `OP_CHECKDATASIG` oracles publish `(msg, dummy_len, w_sig)` (e.g., `dummy_len = 64` for Schnorr covenants or `dummy_len = 1` for compact contracts) without knowing which transactions will consume the attestation.
- **`SIGHASH_ANYONECANPAY` aggregation:** Because `NW_migrations` is uniquely determined by `(Legacy Body, migrations_db)`, omitting `appendix_nw_root` from `w_digest` introduces zero malleability while preserving `SIGHASH_ANYONECANPAY` composability. *(Forward-compatibility note: any future non-witness leaf type `type >= 0x03` carrying user-chosen data MUST specify its own signature commitment rule when present, leaving `NW_migrations`-only and `W_sigs`-only transactions untouched.)*

**Unified `OP_*SIG` Execution Semantics (`nVersion = 5`):** Legacy introspection opcodes inspect only the Legacy Body (`vin`, `vout`) and remain oblivious to extension leaves. Within an `nVersion = 5` transaction, any invocation of `OP_CHECKSIG(VERIFY)`, `OP_CHECKMULTISIG(VERIFY)`, or `OP_CHECKDATASIG(VERIFY)` evaluates each `(sig_bytes, pk)` pair against the `H - 1` `migrations_db` snapshot as follows (after running `CheckSigHashEncoding` first on any candidate all-zero dummy, ensuring mixed migrated/unmigrated `OP_CHECKMULTISIG` scripts advance cleanly across keys without spurious `SCRIPT_ERR_SIG_DER` aborts):

| Key State (H - 1 snapshot) | scriptSig Element (sig_bytes) | Evaluation Result |
| --- | --- | --- |
| Triggered (in migrations_db or deprecated) | Empty ("") | FALSE (no migration check) |
| Triggered | Valid canonical dummy for pk's scheme | Require SHA256(pk) in NW_migrations, all hop challenge windows satisfied for current input utxo_height, and matching (SHA256(pk), target_digest, L) in W_sigs; if all hold, TRUE (mark referenced, defer crypto verify to Pass 3), else FALSE |
| Triggered | Non-empty, non-dummy | FALSE (no inline verify) |
| Untriggered (active, absent from migrations_db) | Empty ("") | FALSE |
| Untriggered | Valid canonical dummy for pk's scheme | Require SHA256(pk) absent from NW_migrations and matching (SHA256(pk), target_digest, L) in W_sigs; if all hold, TRUE (mark referenced, record pk, defer crypto verify to Pass 3), else FALSE |
| Untriggered | Non-empty, non-dummy (or valid-hashtype out-of-range all-zero dummy in OP_CHECKMULTISIG) | Standard legacy inline verification (or FALSE to advance key if an all-zero dummy fails range check in OP_CHECKMULTISIG) |

Matching BCH `SCRIPT_VERIFY_NULLFAIL`, any `FALSE` result on a non-empty `sig_bytes` (including canonical dummies) immediately aborts with `SCRIPT_ERR_SIG_NULLFAIL` in `OP_CHECKSIG(VERIFY)`, `OP_CHECKDATASIG(VERIFY)`, and Schnorr `checkbits` `OP_CHECKMULTISIG(VERIFY)`, while in legacy ECDSA `OP_CHECKMULTISIG(VERIFY)` it advances to the next pubkey (and aborts with `SCRIPT_ERR_SIG_NULLFAIL` only if the overall multisig evaluates `FALSE` with any non-empty signature). In `nVersion = 1` or `2` transactions, any check against a triggered key skips inline verification and evaluates to `FALSE` (respecting `NULLFAIL` and multisig key advancement), preventing spends via triggered keys without breaking unmigrated co-signers in mixed multisigs.

**3-Pass Parallel Validation and Decoupled Verification Budgets:** To preserve full parallel validation across both inputs and signatures—and prevent large PQ witnesses from distorting legacy BCH VM Limits (CHIP-2021-05) or hitting the legacy `sigChecks` density limit (`floor((scriptSig.size() + 60) / 43)`) when using `L = 1` dummies—nodes validate an `nVersion = 5` transaction in three clean passes:

1. **Pass 1 (Structural Parse, Early Rejection, and `NW_migrations` Chain Resolution):**
    - Parse extension leaves, enforcing canonical sorting (raw byte order `memcmp` for 32-byte hashes), non-emptiness, minimal `CompactSize`, `1 <= dummy_len <= MAX_SCRIPT_ELEMENT_SIZE`, and deserialization size caps.
    - **Pre-DB DoS early-rejection invariants:** Prior to performing any `migrations_db` disk lookups, enforce: (a) `W_sigs.sig_count <= floor(tx_serialized_bytes / BYTES_PER_VERIFY_UNIT)` (since every supported scheme has `scheme_verify_weight >= 1`), and (b) when `NW_migrations` is present, `NW_migrations.entry_count <= W_sigs.sig_count` and every `old_pk_hash` in `NW_migrations` MUST appear as `pk_hash` in at least one `W_sigs` entry (checked in a single $O(N + K)$ merge scan over the sorted lists).
    - For each `(old_pk_hash, terminal_pk)` in `NW_migrations`: walk `migrations_db` (from the `H - 1` snapshot) starting at `old_pk_hash` for `1 <= hop_count <= MAX_MIGRATION_HOPS` (`8`), rejecting any missing record or cycle (repeated 32-byte hash) and recording the sequence of `migrations_db` records `M_0 .. M_{hop_count-1}` along the path.
    - Finally, for the terminal key `terminal_pk`: verify `SHA256(terminal_pk) == M_{hop_count-1}.new_pk_hash`, verify `SHA256(terminal_pk)` is **not** present in `migrations_db` (guaranteeing full-chain resolution so a spender cannot stop early and bypass a subsequent rotation or revocation), and verify `terminal_pk` belongs to an **active, non-deprecated signature scheme**.
2. **Pass 2 (Parallel Input Script Execution and Exact Hashing Accounting):**
    - Execute all inputs `0 .. vin.size() - 1` **in parallel** against the `H - 1` `migrations_db` snapshot using the unified `OP_*SIG` table above (each input thread collects a local list of referenced `NW_migrations` indices and `(W_sigs index, verifying_pk)` pairs, merged deterministically prior to Pass 3 for lock-free parallelism).
    - Only the canonical dummy element in `scriptSig` contributes to the legacy input `opCost` budget, and detached/migrated `OP_*SIG` lookups do **not** increment legacy `sigChecks` (they perform zero inline cryptographic verification).
    - **Loop-hashing DoS defense:** Because detached/migrated `OP_*SIG` lookups are exempt from `sigChecks` while loops (`OP_BEGIN`/`OP_UNTIL`) are active on mainnet, **every** detached/migrated `OP_CHECKSIG`, `OP_CHECKMULTISIG` key probe, and `OP_CHECKDATASIG` lookup MUST charge an explicit lookup `opCost` (covering binary search and hop-window checks) plus exact `hashDigestIterations` to the input's CHIP-2021-05 VM budget for all hashes it computes:
        - Precompute and cache once per transaction: `hashPrevouts`, `hashSequence`, `hashOutputs`, and `hashUtxos` (when `SIGHASH_UTXOS` is used), and precompute/cache `HASH256(vout[i])` once per input `i` (0 per-invocation charge, bounding total `SIGHASH_SINGLE` output hashing across the transaction to $O(\text{tx\_size})$).
        - Charge exact `hashDigestIterations` per invocation for `SHA256(pk)`, `SHA256(msg)` (for `OP_CHECKDATASIG`), and the per-invocation BIP-143 `legacy_sighash` preimage including `scriptCode` (for `OP_CHECKSIG`, computed once per invocation; for `OP_CHECKMULTISIG`, computed once per signature, while `SHA256(pk)` and lookup `opCost` are charged per pubkey probe). Empty `sig_bytes` (`""`) short-circuits to `FALSE` before computing `SHA256(pk)` or querying `migrations_db`, and non-empty, non-dummy signatures (including non-dummy probes against triggered keys in `OP_CHECKMULTISIG`) continue to charge standard legacy `sigChecks`.
    - Whenever a canonical dummy hits a `W_sigs` entry: if triggered, verify the Section 5 height-based challenge windows for every hop `M_0 .. M_{hop_count-1}` against the current input's `utxo_height` and mark the `NW_migrations` entry referenced; in all cases, mark the `W_sigs` entry referenced and record its verifying key (`terminal_pk` if migrated, or `pk` if plain-detached—rejecting the transaction if two plain-detached references for the same `pk_hash` ever supply differing `pk` bytes).
3. **Pass 3 (Mandatory Consumption, Density-Bounded `W_sigs` Budget, and Parallel Verification):**
    - Assert that every entry in `NW_migrations` and every entry in `W_sigs` was referenced at least once during Pass 2.
    - Enforce a dedicated density-based transaction-level `W_sigs` verification cost budget tied directly to the transaction's total serialized byte length:

      $$
      \sum_{e \in W_{\text{sigs}}} \text{scheme\_verify\_weight}(e) \le \left\lfloor \frac{\text{tx\_serialized\_bytes}}{\text{BYTES\_PER\_VERIFY\_UNIT}} \right\rfloor
      $$

      where per-scheme verification weights align with CHIP-2026-06 (with `scheme_verify_weight >= 1`) and `BYTES_PER_VERIFY_UNIT` is a consensus constant calibrated prior to lock-in so that every supported scheme $S$ satisfies $\text{min\_entry\_bytes}(S) \ge \text{scheme\_verify\_weight}(S) \times \text{BYTES\_PER\_VERIFY\_UNIT}$ (for example, a 64-byte Schnorr `W_sigs` entry occupies `32 + 32 + 1 + 1 + 64 = 130` bytes at weight 1, requiring `BYTES_PER_VERIFY_UNIT <= 128`—close to BCH's existing `141`-byte block `sigChecks` ratio—so valid batched detached-signature transactions never exhaust their budget). Each unique `W_sigs` entry is verified **exactly once** per transaction, completely decoupled from legacy `scriptSig` VM limits while guaranteeing worst-case block verification CPU scales strictly linearly with serialized block size and ABLA.
    - Cryptographically verify every `W_sigs` entry's `sig` against its recorded verifying key and raw 32-byte `w_digest` **in parallel** across worker threads.

**Multisig and Multi-Hop Remigration:**

- **Uncoordinated $m$-of-$n$ multisig:** Each signer commits and reveals independently for their own `old_pk`. At spend time, whichever $m$ signers participate include their $m$ entries in `NW_migrations` (if migrated) and their $m$ signatures in `W_sigs`, using compact `L = 1` dummies (or scheme-range dummies for legacy size-checking scripts). Lost keys among the remaining $n - m$ signers never block migration, mixed migrated/unmigrated signers interoperate seamlessly during Phases 2–3, and detaching PQ signatures into `W_sigs` eliminates the 10,000-byte `scriptSig` barrier for large PQ multisigs.
- **Arbitrary future remigrations:** If a migrated key `pk_1` (whether a Phase 1 staging key, hashed `secp256k1`, or a CHIP-2026-06 scheme) is later exposed, rotated, or deprecated, the owner reveals an aged `pk_1 -> pk_2` commitment into `migrations_db` and simply supplies `(SHA256(pk_0), pk_2)` in `NW_migrations` with a single `pk_2` signature in `W_sigs` (up to `MAX_MIGRATION_HOPS = 8`), without needing to retain or serialize intermediate public key `pk_1`.

## Security Analysis

### Pre-Quantum Security

Because $\sigma$ signs a domain-separated digest of `(old_pk, secret, new_pk_hash)` and is hashed inside domain-separated $C$, no adversary lacking `old_sk` can create a valid pre-commitment before Q-day. Pre-quantum commitment squatting against exposed P2PK or reused P2PKH keys is computationally infeasible. Furthermore, because `OP_CRYPTOCOMMIT` is a disabled/unassigned opcode pre-activation, commitments cannot be accidentally spent or swept by miners.

### Post-Quantum Security, Overwrite Guarantees, and Deterrence

Once a CRQC exists:

- **Unexposed P2PKH:** The public key remains hidden behind `HASH160` until spend time. An honest owner with an aged commitment wins immediately; even an uncommitted owner can commit, wait 100 blocks, and reveal after Q-day because attackers cannot target an unknown public key.
- **Exposed keys with pre-quantum commitments:** Any post-quantum commitment generated by a QCA necessarily has a strictly greater `commit_height` than the owner's pre-quantum commitment. Under canonical `(commit_height, commit_txid, commit_vout)` ordering:
    - Even if a QCA reveals their post-quantum commitment first, the honest owner simply executes their Reveal transaction at any point during the challenge window and **atomically overwrites `migrations_db[H(old_pk)]`** with their strictly older commitment (with zero insertion-burn requirement on overwrites).
    - Even if an owner sleeps past a QCA's initial window and loses one UTXO, revealing their older commitment upon waking immediately overwrites `migrations_db` and protects all remaining UTXOs, timelocked funds, and covenants under that key.
    - Even if the owner's Phase 1 pre-commitment targeted a fresh `secp256k1` staging key rather than a PQ key, revealing hop 1 and chaining a second commitment `staging_pk -> pq_pk` (100 blocks later) completes migration safely even after Phase 4 deprecation.
- **Deterrence through uncertainty:** Because all `OP_CRYPTOCOMMIT` outputs are publicly visible in count yet cryptographically unlinkable to specific public keys, a QCA deciding whether to expend quantum compute cracking an exposed key cannot know whether a strictly older pre-commitment exists. Combined with the 3–36 month height-based FILO windows, the expected return on attacking exposed addresses drops sharply.

### Mempool Front-Running, Malleability, State Bloat, and Griefing Resistance

- **Reveal front-running, MEV, and mempool pinning:** `OP_CRYPTOCOMMIT` deterministically enforces `outputs[i] == OP_CRYPTOMIGRATE 0x20 <H(old_pk)> 0x20 <H(new_pk)>` using the committed `new_pk_hash`. Keeping `OP_CRYPTOCOMMIT` outputs at minimal dust (~573–1,000 satoshis) and paying `MIN_MIGRATION_INSERT_BURN` + extra fees from a separate signed input eliminates reveal-change MEV theft; front-running an owner's Reveal transaction merely executes the owner's exact migration update for them (and forces the front-runner to pay the insertion burn on new keys). Prohibiting unconfirmed descendants (`max_descendants = 0`) on reveal transactions combined with $O(1)$ strict-age replacement prevents a QCA from pinning an honest overwrite via fee bumps or CPFP chains.
- **Permanent state-bloat resistance:** Requiring `outputs[i].value >= MIN_MIGRATION_INSERT_BURN` on new `migrations_db` insertions imposes an unbypassable coin-burn cost per permanent 112-byte database record—eliminating zero-cost miner state-bloat attacks while keeping overwrites burn-free.
- **Last-block sniping & burst window stacking:** Eliminated by comparing immutable `(commit_height, commit_txid, commit_vout)` and evaluating `H_spend >= max(first_reveal_height + W, last_reveal_height + W_reset)`. Because `first_reveal_height` is fixed and `W_reset` is measured from `last_reveal_height` rather than added cumulatively to `first_reveal_height + W`, an adversary cannot burst-stack extensions or delay any strictly older honest commitment (a holder of $N$ distinct commitments could only shift `last_reveal_height` sequentially against younger claims they already beat, never against an older owner). Once an honest pre-quantum commitment overwrites `migrations_db`, all post-quantum commitments are permanently rejected.
- **End-to-end `TXID` non-malleability (even against a QCA):** Replacing legacy `scriptSig` signatures with canonical all-zero dummies whose exact length `dummy_len` is committed inside `"BCH-WITNESS-SIG-v1"` eliminates post-Q-day `scriptSig` malleation by a QCA holding `old_sk`, prevents inline-to-detached conversion, and allows honest users to permanently retire `old_sk` once migrated. Combined with strict canonical sorting of extension leaves, `NW_migrations` entries, and `W_sigs` entries, minimal `CompactSize` and canonical signature encodings, mandatory consumption, and unique determination of `NW_migrations` from `(Legacy Body, migrations_db)`, no third party can alter `TXID`.

## Provenance, Salvage, and Cross-Chain BTC/BCH Dynamics

### Cost Asymmetry and the Provenance Spectrum

Post-Q-day, valid secp256k1 signatures create bilateral plausible deniability: an original owner moving funds can claim to be a quantum salvager, and a salvager can claim to be the original owner. However, `migrations_db` preserves an immutable, publicly auditable `commit_height` signal:

- An original owner publishes a pre-quantum commitment for dust (~573–1,000 satoshis), whereas a QCA must first expend quantum computation after Q-day and can only produce a strictly younger post-quantum `commit_height`.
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
    - Consequently, even BTC-only holders (using any software signer or hardware device supporting `signmessage` / `sig_mode = 0x01`, though BTC-only hardware devices lacking both `signmessage` and BCH `SIGHASH_FORKID` cannot use `0x01`/`0x02`) can purchase unlinkable, PoW-timestamped cryptographic ownership insurance for ~573–1,000 satoshis of BCH dust.

## Risks and Trade-Offs

- **Off-UTXO reveal monitoring:** Because reveals update `migrations_db` via `OP_CRYPTOMIGRATE` without moving the target UTXO until the challenge window expires, cold-storage users should monitor `OP_CRYPTOMIGRATE` outputs indexed by `SHA256(old_pk)` (via wallets, explorers, or watchtower alert services) rather than checking only UTXO balances. Bidirectional 1-to-1 byte-0 `OP_CRYPTOMIGRATE` enforcement ensures every observed output at or after Phase 2 activation represents a real state transition.
- **Liquidity delay during transition, uncommitted unexposed P2PKH, and chained remigrations:** The first spend after revealing a key incurs a 3–36 month height-based maturity delay depending on UTXO age at reveal (amortized across all UTXOs sharing that key; once mature, all subsequent spends proceed with zero delay). Because `migrations_db` is key-level and cannot prove a public key was never previously exposed, even an *uncommitted* unexposed ancient/dormant P2PKH holder who commits and reveals post-Q-day incurs the full 12–36 month challenge window (an unavoidable trade-off of stateless key-level migration that reinforces active pre-Phase-4 migration). Activating migration infrastructure (Phase 2) ahead of deprecation (Phase 4) allows active users, multisigs, and oracles to mature windows before legacy spends are restricted. Note also that because Pass 2 evaluates every hop `M_0 .. M_{hop_count-1}` against the target UTXO's original `utxo_height`, an ancient or dormant UTXO that rotates `pk_0 -> pk_1` in Phase 2 without sweeping and later chains `pk_1 -> pk_2` in Phase 3 incurs a second 12–36 month window on `M_1` (by design, to protect the ancient UTXO if `pk_1` is ever compromised); wallets should advise ancient/dormant holders to either sweep after Phase 2 maturity or wait to reveal until targeting a PQ scheme.
- **Silent typo bricking on `new_pk_hash`:** Because `OP_CRYPTOCOMMIT` commits to `SHA256(new_pk)` rather than revealing `new_pk` at reveal time, a buggy wallet or manual user who commits a corrupted `new_pk_hash` will not discover the error until after revealing and revoking `old_pk`. Wallets MUST derive `new_pk` deterministically from the seed (or verify `new_pk` locally before signing `C`) and validate against standard reference test vectors.
- **Pre-deprecation partial-spend exposure for hashed `secp256k1` targets:** Users who rotate an exposed key to a fresh `secp256k1` key prior to CHIP-2026-06 should note that spending one UTXO exposes `terminal_pk` in `NW_migrations` (analogous to P2PKH address reuse); remaining UTXOs should be swept together or chained to another fresh key.
- **Reveal fee/burn funding and pre-commit privacy:** Because `OP_CRYPTOMIGRATE` outputs are unspendable (no CPFP) and `sig_payload` does not bind reveal change outputs, commitment UTXOs MUST be kept at minimal dust (~573–1,000 satoshis) and any insertion burn (`MIN_MIGRATION_INSERT_BURN`) or extra reveal fee MUST be supplied by a separate signed input at index $k \neq i$. Wallets must never fund a pre-commitment from the unexposed P2PKH key it protects.
- **Rare legacy covenant edge cases:** Immutable legacy covenants that strictly assert `OP_TXVERSION == 2`—or pre-May-2022 preimage-extraction covenants that hardcode `0x02000000` in their reconstructed BIP-143 preimage—will not accept `nVersion = 5` transactions; hypothetical covenants that test raw signature bytes directly as a script boolean (`OP_IF` / `OP_VERIFY` on `sig`) would evaluate an all-zero canonical dummy `0x00 * L` as `FALSE` (whereas `OP_SIZE`, `OP_SPLIT`, and `OP_*SIG` work normally); and pre-May-2022 preimage-extraction covenants relying on publicly known dummy keys (e.g., `sk = 1, pk = G`) become griefable once `secp256k1` is deprecated (as anyone knowing `sk = 1` could migrate `G`). Holders of such contracts should migrate them prior to Phase 4 deprecation (or, if preserving a dummy key were ever desired, pre-commit `G` to a publicly disclosed keypair).
- **Large PQ remigrations and `scriptSig` element limits:** While `W_sigs` plain detachment already allows spending >10 kB PQ schemes (`SLH-DSA-128f` / `192` / `256`, 17–50 kB) using 1–2 byte canonical dummies under BCH's current 10,000-byte `MAX_SCRIPT_ELEMENT_SIZE` limit, *revealing a remigration from* a >10 kB PQ scheme via `OP_CRYPTOCOMMIT` will require either raising script element limits (e.g., to 100,000 bytes as in TXv5) or adding a future `nVersion = 5` witness leaf type for detached reveal payloads.
- **`migrations_db` and UTXO state considerations:** Every unique revealed `old_pk` adds one fixed 112-byte record to `migrations_db` (economically bounded by `MIN_MIGRATION_INSERT_BURN` plus 100-block-mature commitments), and future AssumeUTXO or UTXO-commitment schemes will need to commit to `migrations_db` alongside `chainstate`. Superseded or unrevealed target-hedging pre-commitments remain permanently unspendable dust UTXOs.
- **Opcode reservation coordination:** Because `OP_CRYPTOCOMMIT` outputs are created prior to full protocol activation, node maintainers and CHIP authors MUST preserve the reserved opcode byte across intervening annual upgrades, freeze all `sig_mode` signing formats (including `0x02` firmware testing) beforehand, and verify bare P2S relay acceptance across node implementations.

## Evaluation of Alternatives

### 1. Non-Breaking Format Alternatives (`PFX` Carrier Output & `vin[0]` `scriptSig` Prefix)

As analyzed in the 2021 Bitcoin Cash Node Technical Bulletin (*Evaluate Viability of Transaction Format or ID Change*, bitcoincashautist, 2021), modifying raw transaction serialization or `TXID` breaks the universal parser assumption across non-node software (explorers, indexers, exchanges, hardware wallets, SPV clients, and libraries) and carries a high burden of proof: whenever a node-contained non-breaking alternative (such as CashTokens' `0xEF` `scriptPubKey` prefix, which superseded `CHIP-2021-01-PMv3`) delivers comparable functionality, the non-breaking approach is strongly preferred.

Accordingly, both non-breaking extension patterns from the 2021 bulletin were evaluated for PQKM and post-quantum witnesses:

- **0-Satoshi `PFX` Carrier Output:** Immediately fails two hard requirements: (1) injecting a carrier output mutates `vout`, breaking immutable legacy covenants that assert exact `OP_TXOUTPUTCOUNT`, output indices, or output bytecodes; and (2) because `vout` is committed inside BIP-143 `hashOutputs`, a carrier output cannot hold detached signatures (`W_sigs`) without redefining BIP-143 sighash to exclude it, breaking pre-introspection covenants.
- **`vin[0]` `scriptSig` Magic Prefix (e.g., `0xEE <NW_migrations> <W_sigs>` stripped before VM execution):** While this preserves `nVersion = 1/2` and flat `TXID = HASH256(raw_tx)`, it breaks down in the post-quantum regime:

| Dimension | vin[0] scriptSig Prefix (Non-Breaking) | CHIP-2026-12 nVersion = 5 Merkle-Root |
| --- | --- | --- |
| Legacy raw-TX parsers and TXID | Preserved for small TXs, but 50-100 kB vin[0] trips 10 kB script caps | Opt-in additive suffix + 3-hash TXID wrapper for v5; v1/v2 untouched |
| Post-quantum SPV and HW wallet proofs | Fails: flat HASH256 forces downloading 17-50+ kB PQ sigs to verify TXID | Constant 2-hash (64B) proof of ~200B Legacy Body L_0 |
| Multi-party / ANYONECANPAY semantics | Awkward: TX-wide witness stuffed into party 0's input scriptSig | Clean TX-level non_witness_root and witness_root |
| Immutable OP_TXVERSION == 2 covenants | Preserved (uses nVersion = 2) | Incompatible with nVersion = 5 |
| Future PQ extensibility | Stacked ad-hoc prefix hacks inside vin[0] | Typed Merkle leaves (detached reveals, aggregate PQ sigs, etc.) |

The 2021 bulletin explicitly distinguished **existential security maintenance** from speculative feature optimizations, concluding that breaking the transaction format or `TXID` is justified only when survival-level requirements make non-breaking alternatives strictly worse. Quantum migration and post-quantum signature sizes clear that exact threshold:

1. **Flat `TXID = HASH256(raw_tx)` fails SPV and hardware wallets under PQ signatures:** Under 64-byte Schnorr signatures, flat `TXID` hashing is cheap—which is why neither PMv3 nor TXv5 needed a Merkle-root `TXID`. Under 8–50 kB stateless PQ signatures (or 50–100 kB multisigs), flat `HASH256` forces every SPV mobile wallet and RAM-constrained hardware signer (which hashes `prev_tx` to verify spent input values) to download and hash 50x–250x more bytes just to verify a ~200-byte payment. Only a Merkle-root `TXID` separating `L_0` from `witness_root` solves this while preserving BCH's single-`TXID` invariant (avoiding SegWit's dual-ID split).
2. **`vin[0]` prefixes partially break userspace anyway at PQ sizes:** Unlike CashTokens' ~40-byte `0xEF` prefix, stuffing 50–100 kB of `W_sigs` into `vin[0].scriptSig` violates hardcoded 10,000-byte `MAX_SCRIPT_SIZE` sanity checks in many existing non-node deserializers—incurring ecosystem breakage without delivering SPV witness skipping or clean extensibility.
3. **Minimal surgical diff over v1/v2:** Following the 2021 bulletin's design principles, CHIP-2026-12 preserves the 4-byte `uint32` `nVersion` field (context-free parsing via the first unused version `nVersion = 5`), keeps the entire Legacy Body (`vin`, `vout`, `nLockTime`) byte-for-byte identical to v1/v2, and leaves standard v1/v2 transactions completely unaffected.

### 2. Building on CHIP-2021-01 (PMv3) or CHIP-2025-01 (TXv5) Detached Signatures

[CHIP-2025-01 (TXv5)](https://bitcoincashresearch.org/t/chip-2025-01-txv5-transaction-version-5/1490) (evolving from the withdrawn [CHIP-2021-01-PMv3](https://bitcoincashresearch.org/t/chip-2021-01-pmv3-version-3-transaction-format/265)) proposes a comprehensive Version 5 transaction format featuring **detached signatures** appended after `nLockTime`, unified 100,000-byte bytecode/stack limits, non-push unlocking bytecode, read-only inputs, and fractional satoshi/CashToken encodings.

TXv5 shares an important structural insight with this proposal: trailing signature/witness data placed after `nLockTime` can be excluded from signing serialization (`SIGHASH_DETACHED`) while still being committed to by a single unified `TXID`. In principle, TXv5 could be extended for post-quantum migration by lifting its 73-byte detached signature cap, adding a key-migration section before `nLockTime`, and routing deprecated `OP_*SIG` checks through detached signatures.

However, CHIP-2026-12 opts for a minimal, **generalized Merkle-root transaction extension** over depending on TXv5 for four reasons:

| Dimension | CHIP-2025-01 (TXv5) | CHIP-2026-12 Merkle-Root Extension |
| --- | --- | --- |
| Ecosystem upgrade surface | Rewrites entire TX encoding (1B version, fractional sats/tokens, sequence bitfield) | Leaves legacy v1/v2 body untouched (L_0 == legacy TXID); opt-in trailing leaves |
| Deployment coupling | Non-urgent long-term vision; high friction for wallets, exchanges, hardware signers | Urgency-decoupled; deployable rapidly ahead of a CRQC threat |
| Immutable covenant and detach compatibility | Replaces scriptSig sigs with 1-2B indices; only SIGHASH_DETACHED (0x40); no OP_CHECKDATASIG | Uses bounded canonical 0x00 dummies (L = 1 or scheme range) + arbitrary sighash_type; preserves OP_SIZE, OP_SPLIT, and OP_CHECKDATASIG |
| Extensibility and SPV proofs | Flat HASH256 over full TX; adding new regions alters truncation/sighash rules | Typed Merkle leaves (non_witness_root + witness_root); constant 2-hash SPV proof for L_0 without downloading PQ witnesses |

- **Decoupling quantum readiness from a full encoding overhaul:** Unlike PMv3 and TXv5—whose primary motivations (fractional satoshis/tokens, compact integer encodings, read-only input deduplication) have non-urgent timelines or non-breaking alternatives—quantum defense cannot be gated on rewriting every transaction field across exchanges, hardware wallets, and indexers. Keeping the legacy transaction body byte-for-byte intact minimizes disruption to existing parsing stacks.
- **Retroactive compatibility with immutable legacy contracts and general detached witnesses:** TXv5 detached signatures push a 1–2 byte index (`OP_0`–`OP_16`) in place of a signature under a single `SIGHASH_DETACHED` mode, without `OP_CHECKDATASIG` support. Using bounded canonical all-zero dummies (`0x00 * L` or `0x00 * L || sighash_type`) and matching migrated or plain-detached witness signatures by `(pk_hash, target_digest, dummy_len)` in `W_sigs` handles every pre-existing P2PK, P2PKH, multisig, covenant, and `OP_CHECKDATASIG` oracle script unmodified—while simultaneously delivering full general-purpose detached signatures (`M = 0, K = 1`) for active keys.
- **Typed Merkle-tree extensibility and lightweight SPV verification:** Because TXv5 computes a flat `HASH256` across the entire transaction, introducing additional non-witness vs. witness regions later requires redefining sighash truncation boundaries and forces SPV/hardware wallets to download full PQ witnesses. Separating `non_witness_root` (committing to `L_0` and `appendix_nw_root`) from `witness_root` yields a permanent, forward-compatible container with constant 2-hash SPV proofs of `L_0`.

### 3. Contract-Layer Migrations Using TXv5 Read-Only Inputs and CashTokens

An earlier iteration of this proposal (v0.1–v0.2) explored representing revealed credentials as CashTokens NFTs authenticated via TXID unpacking and referenced contention-free using **read-only inputs** (as proposed in TXv5 via sequence number bit 23).

While read-only inputs are valuable for new zero-knowledge and library-deduplication covenants, relying on them for legacy cryptographic migration introduces three problems:

- **Implicit-burn and introspection hazards for pre-existing covenants:** As identified during review of TXv5, injecting read-only inputs into `vin` can violate invariants of already-deployed covenants that enforce exact `OP_TXINPUTCOUNT` values or rely on sibling inputs implicitly burning CashTokens. Requiring locking-bytecode opt-in prefixes solves this for *future* covenants, but cannot retroactively protect immutable legacy covenants already on-chain.
- **Layer mixing and state duplication:** Tracking key-migration state inside CashTokens requires duplicating consensus history in UTXO metadata, enforcing rigid pre-commit transaction shapes for TXID unpacking, and splitting spend logic across separate P2PK/P2PKH vs. P2S/P2SH challenge paths (with external BCH bonds).
- **Superiority of a dedicated consensus index (`migrations_db`):** Treating key revocation/migration directly as a consensus database (`SHA256(old_pk) -> SHA256(new_pk)`) with prunable byte-0 `OP_CRYPTOMIGRATE` outputs keeps `vin` completely untouched, evaluates FILO block-height windows natively at spend time, and handles P2PK, P2PKH, multisigs, covenants, and `OP_CHECKDATASIG` oracles uniformly.

### 4. Forward Compatibility, Modularity, and Convergence with TXv5

CHIP-2026-12 and CHIP-2025-01 are complementary rather than mutually exclusive:

- **Potential companion-CHIP modularity:** Because the generalized `nVersion = 5` Merkle-root extension and `W_sigs` plain witness detachment (`M = 0, K = 1`) are independently useful to CHIP-2026-06 (large stateless PQ signatures) and future protocol upgrades, Sections 6–7 (the `nVersion = 5` container and `W_sigs` leaf) may optionally be factored out into a standalone foundational CHIP while keeping CHIP-2026-12 focused strictly on `OP_CRYPTOCOMMIT`, `OP_CRYPTOMIGRATE`, `migrations_db`, challenge windows, and `NW_migrations` (leaf `type = 0x01`).
- **Sub-CHIP synergy:** Independent, backwards-compatible components extracted from TXv5—specifically the **unified 100,000-byte bytecode/stack limits**—align directly with post-quantum signature and remigration payload sizes.
- **Future TXv5 convergence:** Should a new core transaction encoding (compact headers, fractional satoshis/CashTokens) activate later, it can adopt the exact same two-subtree Merkle-root extension framework—setting `L_0 = HASH256(new_core_body)` and reusing `W_sigs` cleanly as its unified detached-signature witness leaf. Conversely, if TXv5 activates first, `NW_migrations` and `W_sigs` can be layered as Merkle-root appendices atop the v5 core body.
- **Version number coordination (`nVersion = 5`):** Both CHIP-2026-12 and CHIP-2025-01 target `nVersion = 5` as the first historically unused transaction version on BCH (historical `nVersion = 3` and `4` transactions exist on-chain). Whichever proposal activates first claims `nVersion = 5`; the subsequent upgrade either adopts the next free version (`nVersion = 6`) or converges both encodings under a unified `nVersion = 5` specification.

## References

- Stewart, I., Ilie, D., Zamyatin, A., Werner, S., Torshizi, M.F., & Knottenbelt, W.J. (2018). *Committing to Quantum Resistance: A Slow Defence for Bitcoin against a Fast Quantum Computing Attack*. IACR Cryptology ePrint Archive, 2018/213. [IACR ePrint 2018/213](https://eprint.iacr.org/2018/213)
- Dreyzehner, J. (2021). *CHIP-2021-01-PMv3: Version 3 Transaction Format* (Withdrawn). [Bitcoin Cash Research](https://bitcoincashresearch.org/t/chip-2021-01-pmv3-version-3-transaction-format/265)
- bitcoincashautist (2021). *Bitcoin Cash Node Technical Bulletin: Evaluate Viability of Transaction Format or ID Change* (2021-12-23).
- bitcoincashautist (2023). *Quantum-resistant One-time-use Lock*. [Bitcoin Cash Research](https://bitcoincashresearch.org/t/quantum-resistant-one-time-use-lock/1197)
- Dreyzehner, J. (2024–2025). *CHIP-2024-12 P2S: Pay to Script*. [Bitcoin Cash Research](https://bitcoincashresearch.org/t/chip-2024-12-p2s-pay-to-script/1451)
- Dreyzehner, J. (2025). *CHIP-2025-01 TXv5: Transaction Version 5*. [Bitcoin Cash Research](https://bitcoincashresearch.org/t/chip-2025-01-txv5-transaction-version-5/1490)
- Dreyzehner, J. (2025). *Quantumroot: Quantum-Secure Vaults for Bitcoin Cash*. [Quantumroot Blog](https://blog.bitjson.com/quantumroot/)
- mainnet_pat & bitcoincashautist (2026). *CHIP-2026-06: Post-Quantum and Hybrid Signatures*. [Bitcoin Cash Research](https://bitcoincashresearch.org/t/chip-2026-06-post-quantum-and-hybrid-signatures/1864)
- mainnet_pat (2026). *PostQuantum vault based on SPHINCS+ possible right now*. [Bitcoin Cash Research](https://bitcoincashresearch.org/t/postquantum-vault-based-on-sphincs-possible-right-now/2735)
- Google Quantum AI (2026). *Securing Elliptic Curve Cryptocurrencies against Quantum Vulnerabilities: Resource Estimates and Mitigations*. [Whitepaper PDF](https://quantumai.google/static/site-assets/downloads/cryptocurrency-whitepaper.pdf)

## Changelog

- **v0.3 (WIP) – 2026-12-11**
    - Complete architectural rewrite building on the same core pre-commitment and immutable birth-height ratchet concept; updated title to *CHIP-2026-12: Post-Quantum Key Migration (PQKM) for Bitcoin Cash (BCH)*.
    - **Pure consensus `migrations_db` layer:** Replaced CashTokens NFTs, TXID unpacking, the Path A / Path B split, and challenge bonds with a dedicated consensus index (`OP_CRYPTOCOMMIT` -> prunable byte-0 `OP_CRYPTOMIGRATE` with an anti-state-bloat insertion burn), block-start snapshot semantics, native height-based FILO challenge windows, and unpinnable strict-age mempool replacement.
    - **Multi-mode pre-commitments & Phase 1 readiness:** Added domain-separated commitments supporting software wallets (`0x00`), legacy `signmessage` (`0x01`), and immutable TX-only hardware wallets (`0x02`), plus a scheme-agnostic staging-key path and phased deployment decoupled from both CHIP-2026-06 and scheme deprecation.
    - **Generalized `nVersion = 5` Merkle-root TX extension:** Introduced an opt-in trailing appendix (`NW_migrations` + `W_sigs`) with a domain-separated Merkle-root `TXID` (preserving the v1/v2 Legacy Body verbatim with a constant 2-hash SPV proof), supporting both migrated spends and plain detached PQ witnesses (`M = 0, K = 1`).
    - **Canonical dummies & 3-pass parallel validation:** Replaced legacy dual-signing with bounded all-zero `scriptSig` dummies preserving `OP_SIZE`, `OP_SPLIT`, and `OP_CHECKSIG = OP_SIGHASH + OP_CHECKDATASIG` composability, paired with strict anti-malleation rules, VM loop-hashing accounting, and decoupled density-bounded `W_sigs` verification budgets.
    - **Evaluation of Alternatives:** Added comparative analysis against non-breaking `PFX` carrier/prefix patterns (2021 BCHN Technical Bulletin), `CHIP-2021-01-PMv3`, and `CHIP-2025-01 (TXv5)`.
- **v0.2 – 2026-12-04**
    - Unified migration targets onto 32-byte P2SH32 (`target_p2sh32_hash`), adding Script SPHINCS+ P2SH32 and Quantumroot vault support, multi-commitment target hedging, and CHIP-2026-06 v0.2 hybrid-key compatibility.
- **v0.1 – 2026-12-04**
    - Initial CHIP draft superseding the April 2026 concept paper, introducing signature-authenticated 34-byte bare P2S pre-commitments, immutable birth-height ratchet ordering, strict Path A / Path B partitioning, and cross-chain BTC/BCH provenance analysis.

## Copyright

This document is placed in the public domain / MIT-0.
