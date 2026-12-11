# CHIP-2026-12: Post-Quantum Key Migration (PQKM) for Bitcoin Cash (BCH)

        Title: CHIP-2026-12: Post-Quantum Key Migration (PQKM) for Bitcoin Cash (BCH)
        First Submission Date: 2026-12-04
        Owners: bitcoincashautist (ac-A60AB5450353F40E)
        Type: Technical
        Layers: Consensus
        Version: 0.3
        Status: Draft
        Dependencies: CHIP-2026-06: Post-Quantum and Hybrid Signatures

((link to discussion))[https://bitcoincashresearch.org/t/chip-2026-12-post-quantum-key-migration-pqkm-for-bitcoin-cash-bch/2732]

## Summary

This proposal specifies a consensus-level key revocation and migration protocol enabling Bitcoin Cash (BCH) users to securely transition funds and contracts from compromised signature schemes (primarily standalone secp256k1 ECDSA/Schnorr after the emergence of a Cryptographically Relevant Quantum Computer, or CRQC) to post-quantum (PQ) or newer signature schemes defined under CHIP-2026-06.

Rather than encoding migration state inside complex contract layers, this CHIP treats the transition strictly as a **consensus key-migration database** paired with a **generalized Merkle-root transaction extension**:

- **Commit (`OP_CRYPTOCOMMIT`):** Users anchor unlinkable, signature-authenticated pre-commitments on-chain today as minimal 34-byte bare P2S dust outputs (`0x20 <32-byte C> OP_CRYPTOCOMMIT`, no tokens), tracked in the UTXO set with their exact creation height `Coin::nHeight`.
- **Reveal (`OP_CRYPTOMIGRATE` -> `migrations_db`):** After activation, spending a mature pre-commitment UTXO forces a provably unspendable `0`-satoshi matching output (`<H(old_pk)> <H(new_pk)> OP_CRYPTOMIGRATE`) and inserts or overwrites an entry in a lightweight consensus index `migrations_db` (`H(old_pk) -> H(new_pk)`). Overwrites are permitted strictly when the revealing commitment is older under canonical `(commit_height, commit_txid, commit_vout)` ordering.
- **Spend (Generalized Merkle-Root TX Extension):** When consensus deprecates a standalone signature scheme, legacy scripts continue to execute untouched with valid legacy signatures. Any deprecated-key `OP_CHECKSIG`, `OP_CHECKMULTISIG`, or `OP_CHECKDATASIG` invocation that evaluates `TRUE` additionally looks up its key-update chain in a non-witness transaction appendix (verifying height-based challenge windows directly against `migrations_db`) and verifies a corresponding CHIP-2026-06 post-quantum signature in a witness appendix.

Because the mechanism operates uniformly at the `OP_*SIG` layer, P2PK, P2PKH, bare/P2SH multisig, stateful CashTokens covenants, and `OP_CHECKDATASIG` oracles all migrate seamlessly without breaking transaction-shape invariants, and the exact same mechanism handles arbitrary multi-hop remigrations if any future post-quantum scheme is ever broken.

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

The protocol operates across two deployment phases and three consensus primitives:

1. **Pre-Activation (Immediate, upon opcode reservation):** Users publish 34-byte bare P2S dust outputs (`0x20 <32-byte C> OP_CRYPTOCOMMIT`, no tokens). Because `OP_CRYPTOCOMMIT` is a disabled/unassigned opcode pre-activation, these outputs are provably unspendable while accumulating exact immutable block age (`Coin::nHeight`) in the UTXO set.
2. **Post-Activation (Upon deprecation of a standalone signature scheme):**
    - **Reveal (`OP_CRYPTOMIGRATE`):** Spending a mature `OP_CRYPTOCOMMIT` UTXO proves knowledge of `(old_pk, secret, new_pk_hash, sigma)` and produces a prunable `0`-satoshi `<H(old_pk)> <H(new_pk)> OP_CRYPTOMIGRATE` output at matching index `i`, inserting or strictly-older-overwriting `migrations_db[H(old_pk)]`.
    - **Spend (Merkle-Root TX Extension):** Any transaction executing a deprecated-key `OP_CHECKSIG`, `OP_CHECKMULTISIG`, or `OP_CHECKDATASIG` that evaluates `TRUE` continues to provide a valid legacy signature in `scriptSig`, and additionally attaches:
        - A **non-witness migration appendix** containing the public-key update chain(s) verified against `migrations_db` and height-based challenge windows.
        - A **witness appendix** containing the terminal CHIP-2026-06 PQ signature(s) for each distinct `(old_pk, digest)` invocation.

## Technical Specification

### 1. Reserved Opcodes

This CHIP reserves two opcodes from the disabled/unassigned opcode space (explicitly **not** `OP_NOP4`–`OP_NOP10`, which are spendable by miners prior to activation):

- `OP_CRYPTOCOMMIT` (opcode byte `TBD_1`): Consensus-invalid to execute prior to protocol activation. Under CHIP-2024-12 (P2S), 34-byte outputs of the form `0x20 <32-byte C> OP_CRYPTOCOMMIT` are standard to relay and mine immediately, and because they do not begin with `OP_RETURN`, full nodes insert them into the UTXO set with their exact creation height `Coin::nHeight`.
- `OP_CRYPTOMIGRATE` (opcode byte `TBD_2`): Provably unspendable output marker (identical to `OP_RETURN` for UTXO-set pruning: never inserted into the UTXO set, always fails if ever executed). Used solely to commit revealed key-migration transitions into the block stream and indexers.

### 2. Commitment Construction and Pre-Commit Output (Pre-Activation)

Let `old_pk` be the exact serialized public key bytes being protected:

- For legacy secp256k1: the exact 33-byte compressed or 65-byte uncompressed public key as used in the locking/unlocking script (removing ambiguity between 2009–2012 uncompressed P2PK keys and modern compressed P2PKH keys).
- For CHIP-2026-06 schemes (in future remigrations): the exact scheme-prefixed public key byte string.

Let `new_pk` be a public key belonging to an active, non-deprecated CHIP-2026-06 stateless PQ or hybrid signature scheme, and let:

$$
\text{old\_pk\_hash} = \text{SHA256}(\text{old\_pk})
$$

$$
\text{new\_pk\_hash} = \text{SHA256}(\text{new\_pk})
$$

Let `secret` be a 32-byte high-entropy secret known only to the owner. For HD wallets, `secret` SHOULD be derived deterministically from the master seed or a dedicated hardened derivation path (never from a non-hardened `xpriv` concatenated with a child private key, which would allow `xpriv` recovery if `xpub` leaks and the child key is quantum-cracked). Signing MUST use deterministic nonce generation (e.g., RFC 6979 for ECDSA/Schnorr) so commitments remain seed-recoverable without separate backup state.

To prevent **pre-quantum commitment squatting** (where an adversary scrapes exposed public keys before Q-day and pre-commits dust to accumulate fake pre-quantum age), the commitment MUST embed a signature $\sigma$ created by `old_sk` at commitment time:

$$
m = \text{SHA256}(\text{"BCH-CRYPTO-MIGRATE-v1"} \parallel \text{varint}(|\text{old\_pk}|) \parallel \text{old\_pk} \parallel \text{secret} \parallel \text{new\_pk\_hash})
$$

$$
\sigma = \text{Sign}_{\text{old\_scheme}}(\text{old\_sk}, m)
$$

$$
C = \text{SHA256}(\text{varint}(|\text{old\_pk}|) \parallel \text{old\_pk} \parallel \text{secret} \parallel \text{new\_pk\_hash} \parallel \text{varint}(|\sigma|) \parallel \sigma)
$$

For offline and legacy hardware wallet compatibility, implementations MAY optionally support a secondary domain tag `"BCH-CRYPTO-MIGRATE-MSG-v1"` framing `m` inside the standard Bitcoin Signed Message digest, verified identically at Reveal time.

**Pre-Commitment Output Rules:** Any transaction may create one or more pre-commitment outputs at any output index. A valid pre-commitment UTXO MUST carry:

- **No CashTokens** (`token_data == none`), and
- The exact 34-byte bare P2S locking bytecode:

```text
0x20 <32-byte C> OP_CRYPTOCOMMIT
```

Standardness/relay policy requires normal dust value (`>= 546` satoshis), while consensus permits any `value >= 0`. No restrictions are imposed on the pre-commitment transaction's input count, output count, or other outputs. Because every commitment is independent and unlinkable, holders MAY anchor multiple pre-commitments for the same `old_pk` targeting different future schemes over time and later reveal whichever target they prefer.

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

After protocol activation, spending an `OP_CRYPTOCOMMIT` UTXO at input index `i` (with prevout `(commit_txid, commit_vout)` and UTXO birth height `commit_height = inputs[i].utxo.nHeight`) is valid if and only if all of the following hold:

1. **Maturity Check (Reorg Safety):** The pre-commitment UTXO MUST have at least `MATURITY_FLOOR = 100` confirmations (`current_block_height - commit_height >= 100`), matching Bitcoin Cash coinbase maturity rules.
2. **Preimage Verification and Stack Discipline:** The unlocking script pushes `(old_pk, secret, new_pk_hash, sigma)` (with `secret.length == 32` and `new_pk_hash.length == 32`), followed by the locking script pushing `C` and executing `OP_CRYPTOCOMMIT` (stack top-to-bottom: `[C, sigma, new_pk_hash, secret, old_pk]`). `OP_CRYPTOCOMMIT` pops all 5 items, recomputes $m$ and $C$, verifies `C == committed_C`, and pushes `TRUE` (`0x01`) upon success so `CLEANSTACK` is satisfied.
3. **Signature Verification:** `sigma` MUST verify over digest $m$ under `old_pk` using the scheme's verification rules (accepting both ECDSA and Schnorr for legacy secp256k1 keys, or the corresponding CHIP-2026-06 verifier for remigrations).
4. **Matching Prunable Output Enforcement (Anti-Front-Running):** The transaction MUST contain an output at the matching index `outputs[i]` with:
    - `value == 0` satoshis (the spent commitment dust contributes to transaction fees),
    - **No CashTokens**, and
    - Exact 67-byte provably unspendable locking bytecode:

```text
0x20 <32-byte SHA256(old_pk)> 0x20 <32-byte new_pk_hash> OP_CRYPTOMIGRATE
```

    Because `outputs[i]` is explicitly indexed by `SHA256(old_pk)` and `new_pk_hash` in the block stream, wallets, explorers, and watchtowers can trivially detect reveal alarms for any monitored key.
5. **Strict Ratchet Update to `migrations_db`:**
    - If `SHA256(old_pk)` is **not** present in `migrations_db`: insert the record with `first_reveal_height = last_reveal_height = current_block_height`.
    - If `SHA256(old_pk)` **is** present as existing record $E$: the reveal transaction is **consensus-invalid** unless `(commit_height, commit_txid, commit_vout) < (E.commit_height, E.commit_txid, E.commit_vout)`. If strictly older, overwrite `new_pk_hash`, `commit_height`, `commit_txid`, `commit_vout`, preserve `first_reveal_height`, and set `last_reveal_height = current_block_height`.
    - If multiple reveals for the same `SHA256(old_pk)` appear within the same block or transaction, they are processed strictly in topological/index order; each subsequent reveal must be strictly older than the preceding one.

### 5. Height-Based Challenge Windows (Evaluated Natively at Spend Time)

Challenge windows require no separate challenge contracts or UTXO movement. Whenever a spend at block height `H_spend` relies on a `migrations_db` record $M$ while validating an input UTXO created at block height `utxo_height = Coin::nHeight`, consensus enforces two block-height maturity inequalities:

$$
H_{\text{spend}} \ge M.\text{first\_reveal\_height} + W(\text{utxo\_height})
$$

$$
H_{\text{spend}} \ge M.\text{last\_reveal\_height} + W_{\text{reset}}
$$

where $W_{\text{reset}}$ (e.g., `4320`–`26280` blocks, ~1–6 months) guarantees reaction time after any contention overwrite without allowing stackable window extensions, and $W(\text{utxo\_height})$ scales with the target UTXO's creation height to establish a first-in-last-out (FILO) throttle against fast-clock quantum harvesting:

| Target UTXO Age Class | Creation Height Range | Suggested Initial Window W(utxo_height) | Rationale |
| --- | --- | --- | --- |
| Ancient (2009-2012) | utxo_height <= 214000 | 105120-157680 blocks (~24-36 months) | Deep cold storage or inheritance recovery |
| Dormant (>2 years old at activation) | 214000 < utxo_height <= H_act - 105120 | 52560 blocks (~12 months) | Inactive holders need substantial reaction time |
| Recently active | utxo_height > H_act - 105120 | 12960 blocks (~3 months) | Active holders monitor alerts promptly |

Exact height thresholds and window constants (including `W_reset`) are configurable prior to consensus lock-in. Note that timelocked UTXOs (`CLTV`/`CSV`) remain protected for their entire remaining timelock duration because an owner can overwrite `migrations_db` at any time before the timelock expires.

### 6. Generalized Merkle-Root Transaction Extension Format (`nVersion = 5`)

Because historical transactions with `nVersion = 3` and `nVersion = 4` exist on-chain prior to BCH's `1 <= nVersion <= 2` consensus enforcement, this CHIP uses `nVersion = 5` (4-byte little-endian `0x05000000`)—the first historically unused transaction version—to activate a generalized transaction extension format.

An `nVersion = 5` transaction serializes the standard legacy body verbatim followed by typed non-witness and witness extension leaves:

```text
[Legacy Body: nVersion (5) | vin | vout | nLockTime]
[Non-Witness Leaf Count: varint M]
[Non-Witness Leaves: NW_1 .. NW_M]   // each encoded as: type (1B) || payload (varbytes)
[Witness Leaf Count: varint K]
[Witness Leaves: W_1 .. W_K]         // each encoded as: type (1B) || payload (varbytes)
```

To eliminate dual encodings, an `nVersion = 5` transaction with `M == 0 && K == 0` is consensus-invalid (extensionless transactions MUST continue using `nVersion = 1` or `2`).

**Domain-Separated Merkle-Root `TXID`:** Let $L_0 = \text{HASH256}(\text{Legacy Body})$ be the exact legacy transaction hash. For any extension leaf $X$, define its domain-separated leaf hash as:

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
- **Clean sighash separation:** `appendix_nw_root` commits to all non-witness appendices *without* including `L_0` (`scriptSig`), allowing PQ signatures to authenticate non-witness appendices while preserving 1-round multi-party signing and partial sighash modes.
- **Raised witness limits:** General transaction and witness size limits are raised on `nVersion = 5` transactions to accommodate large post-quantum multi-signature witness payloads (e.g., $m$-of-$n$ FIPS 205 SPHINCS+ multisigs exceeding 10 kB).

**Defined Appendix Leaf Types:** This CHIP defines two initial leaf types (remaining type bytes are reserved for future extensions):

1. **Non-Witness Leaf `type = 0x01` (`NW_migrations`):** Contains a list of public-key migration chains:

```text
chain_count (varint)
for each chain:
    hop_count (1 byte, 1 <= hop_count <= MAX_MIGRATION_HOPS = 8)
    pk_0 (varbytes)        // deprecated original public key
    pk_1 (varbytes)        // intermediate or terminal migrated public key
    ...
    pk_{hop_count} (varbytes)  // terminal active CHIP-2026-06 public key
```

2. **Witness Leaf `type = 0x02` (`W_pq_sigs`):** Contains a list of post-quantum witness signatures keyed by `(old_pk_hash, target_digest)`:

```text
sig_count (varint)
for each entry:
    old_pk_hash (32 bytes)    // SHA256(pk_0)
    target_digest (32 bytes)  // pq_sighash (for OP_CHECKSIG/MULTISIG) or SHA256(msg) (for OP_CHECKDATASIG)
    pq_sig (varbytes)         // CHIP-2026-06 signature by terminal pk_{hop_count}
```

**Consensus Anti-Malleation Rules (Uniqueness and Mandatory Consumption):**

- Leaf types MUST NOT repeat within `NW_1 .. NW_M` or within `W_1 .. W_K`, and every leaf type present MUST be recognized by consensus.
- Every chain in `NW_migrations` MUST have a unique `pk_0` and MUST be referenced by at least one `TRUE` deprecated `OP_*SIG` evaluation.
- Every entry in `W_pq_sigs` MUST have a unique `(old_pk_hash, target_digest)` pair and MUST be referenced by at least one `TRUE` deprecated `OP_*SIG` evaluation.
- No third party can append unreferenced chains, duplicate witness entries, or unknown leaves to mutate `TXID`.

### 7. Deprecated `OP_*SIG` Verification Rules

**Scope of Deprecation (CHIP-2026-06 v0.2 Hybrid Compatibility):** When consensus marks a signature scheme `S` (initially secp256k1 ECDSA/Schnorr) as **deprecated**, restrictions apply strictly to **standalone** public keys of scheme `S`. Under CHIP-2026-06 v0.2, compound hybrid keys (such as `secp256k1 + SLH-DSA / SPHINCS+`) enforce AND semantics and remain fully quantum-secure while their PQ leg is active; accordingly, hybrid keys with an active PQ leg are **not** restricted by standalone `secp256k1` deprecation.

**Uniform Execution Rule Across All Script Types:** Legacy script execution runs identically to today across P2PK, P2PKH, bare multisig, P2S, and P2SH inputs:

- A valid legacy signature MUST still be provided in `scriptSig` (preserving legacy script semantics, stack layout, `OP_SIZE` checks, and all covenant introspection invariants).
- Legacy introspection opcodes inspect only the Legacy Body (`vin`, `vout`) and remain oblivious to extension leaves.
- Whenever any invocation of `OP_CHECKSIG`, `OP_CHECKSIGVERIFY`, `OP_CHECKMULTISIG`, `OP_CHECKMULTISIGVERIFY`, `OP_CHECKDATASIG`, or `OP_CHECKDATASIGVERIFY` validates a **standalone deprecated-scheme public key `old_pk`** and **evaluates to `TRUE`** (checks returning `FALSE`, such as empty dummy slots under `NULLFAIL`, do not trigger migration enforcement), consensus additionally enforces:

1. **Migration Chain Resolution (`NW_migrations`):** Locate a chain in `NW_migrations` with `pk_0 == old_pk` and `1 <= hop_count <= 8`. For every hop `j` from `0` to `hop_count - 1`:
    - Look up `M_j = migrations_db[SHA256(pk_j)]` (MUST exist).
    - Verify `M_j.new_pk_hash == SHA256(pk_{j+1})`.
    - Verify height-based challenge windows for the current input's `utxo_height = inputs[i].utxo.nHeight`:
        - `current_block_height >= M_j.first_reveal_height + W(utxo_height)`
        - `current_block_height >= M_j.last_reveal_height + W_reset`
    - Verify that the terminal key `new_pk = pk_{hop_count}` belongs to an **active, non-deprecated CHIP-2026-06 scheme** (including hybrid keys with an active PQ leg).
2. **Per-Invocation PQ Witness Verification (`W_pq_sigs`):** Compute `target_digest` for this exact opcode invocation and verify a matching entry `(SHA256(old_pk), target_digest, pq_sig)` in `W_pq_sigs` using CHIP-2026-06 verification under `new_pk`:
    - **For `OP_CHECKSIG` / `OP_CHECKMULTISIG`:** Let `legacy_sighash` be the exact 32-byte sighash digest already computed for this legacy signature check (capturing the exact input outpoint, `scriptCode` / `OP_CODESEPARATOR`, value, `nSequence`, and `sighash_type`, without `scriptSig`), and let `nw_commitment` be:
        - `HASH256(chain_bytes)` (the serialized bytes of this key's own chain in `NW_migrations`) if `SIGHASH_ANYONECANPAY` (`0x80`) is set on the legacy signature, allowing aggregators to combine multiple `ANYONECANPAY` contributors' chains into `NW_migrations` without invalidating signatures;
        - `appendix_nw_root` otherwise, binding the signature to every non-witness extension leaf in the transaction while still excluding `L_0` (`scriptSig`) so multi-party transactions (such as CashFusion or atomic swaps) remain signable in 1 round.

      Compute:

$$
\text{pq\_sighash} = \text{SHA256}(\text{"BCH-PQ-SIGHASH-v1"} \parallel \text{legacy\_sighash} \parallel \text{nw\_commitment})
$$

      Look up `(SHA256(old_pk), pq_sighash)` in `W_pq_sigs` and verify `pq_sig` against `pq_sighash` under `new_pk`. Because each distinct `(old_pk, pq_sighash)` pair has its own witness entry, multiple `OP_CHECKSIG` invocations of the same key across different inputs, `OP_CODESEPARATOR` positions, or sighash flags are all individually authenticated.
    - **For `OP_CHECKDATASIG`:** Let `msg` be the exact message bytes passed to `OP_CHECKDATASIG` in Script, and set `target_digest = SHA256(msg)`. Look up `(SHA256(old_pk), SHA256(msg))` in `W_pq_sigs` and verify `pq_sig` over `msg` under `new_pk` using CHIP-2026-06 `OP_CHECKDATASIG` rules. (Omitting `appendix_nw_root` from `OP_CHECKDATASIG` ensures off-chain migrated oracles can continue signing transaction-independent attestations.)

**Multisig and Multi-Hop Remigration:**

- **Uncoordinated $m$-of-$n$ multisig:** Each signer commits and reveals independently for their own `old_pk`. At spend time, whichever $m$ signers participate include their $m$ migration chains in `NW_migrations` and their $m$ PQ signatures in `W_pq_sigs`. Lost keys among the remaining $n - m$ signers never block migration, and raising witness limits removes the 10,000-byte `scriptSig` barrier for large PQ multisigs.
- **Arbitrary future remigrations:** If a migrated CHIP-2026-06 scheme `pk_1` is later broken and deprecated, the owner reveals an aged `pk_1 -> pk_2` commitment into `migrations_db` and supplies the 2-hop chain `(pk_0 -> pk_1 -> pk_2)` in `NW_migrations` with a single `pk_2` signature in `W_pq_sigs` (up to `MAX_MIGRATION_HOPS = 8`).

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
- **Appendix malleability:** Because `pq_sighash` commits to `appendix_nw_root` (or `HASH256(chain_bytes)` under `SIGHASH_ANYONECANPAY`) and consensus enforces uniqueness and mandatory consumption of all extension leaves and entries, third parties cannot mutate, duplicate, or append unreferenced leaves without invalidating the transaction.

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

## Deployment Roadmap

1. **Phase 1 — Stateless PQ Registry (CHIP-2026-06):** Activate generic `OP_*SIG` dispatch with FIPS 205 SLH-DSA / SPHINCS+ (`secp256k1 + SPHINCS+` hybrid) so users have a conservative, standardized `new_pk` target.
2. **Phase 2 — Opcode Reservation and Pre-Commitment Rollout (Immediate):** Reserve `OP_CRYPTOCOMMIT` and standardize the 34-byte bare P2S commitment format (`0x20 <32-byte C> OP_CRYPTOCOMMIT`, enabled by CHIP-2024-12) so wallets and cold-storage users can begin aging commitments well ahead of any deprecation fork.
3. **Phase 3 — Protocol Activation (Pre-Q-Day or Emergency Upgrade):** Activate `OP_CRYPTOCOMMIT` Reveal rules, `OP_CRYPTOMIGRATE`, `migrations_db`, the generalized `nVersion = 5` Merkle-root transaction extension format, and deprecation rules for standalone secp256k1 spends (with a recommended 12+ month notice period where feasible).
4. **Phase 4 — Future Agility:** Add lighter stateless schemes to the CHIP-2026-06 registry as cryptanalysis matures; users retain `OP_CRYPTOCOMMIT` and multi-hop `migrations_db` chains as permanent insurance against any future cryptographic break.

## Risks and Trade-Offs

- **Off-UTXO reveal monitoring:** Because reveals update `migrations_db` via `OP_CRYPTOMIGRATE` without moving the target UTXO until the challenge window expires, cold-storage users should monitor `OP_CRYPTOMIGRATE` outputs indexed by `SHA256(old_pk)` (via wallets, explorers, or watchtower alert services) rather than checking only UTXO balances.
- **Liquidity delay during transition:** The first spend after revealing a key incurs a 3–36 month height-based maturity delay depending on UTXO age (amortized across all UTXOs sharing that key; once mature, all subsequent spends proceed with zero delay).
- **`migrations_db` state growth:** Every unique revealed `old_pk` adds one fixed 112-byte record to `migrations_db`. Requiring a real fee-paying pre-commitment transaction (mined at least 100 blocks prior) plus a reveal transaction makes state bloat economically self-limiting, and `OP_CRYPTOMIGRATE` outputs themselves are never stored in the UTXO set.
- **Opcode reservation coordination:** Because `OP_CRYPTOCOMMIT` outputs are created prior to full protocol activation, node maintainers and CHIP authors MUST preserve the reserved opcode byte across intervening annual upgrades.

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
- **Retroactive compatibility with immutable legacy contracts:** TXv5 detached signatures are designed for newly authored transactions that push a 1–2 byte index (`OP_0`–`OP_16`) *in place of* a signature in `scriptSig` under a single `SIGHASH_DETACHED` mode. Existing legacy covenants may hardcode `OP_SIZE` checks on 64-byte Schnorr signatures, rely on specific sighash flags (`SIGHASH_SINGLE`, `SIGHASH_ANYONECANPAY`), or verify off-chain oracle messages via `OP_CHECKDATASIG`. Keeping the legacy signature in `scriptSig` and matching PQ witness signatures by `(old_pk_hash, target_digest)` in `W_pq_sigs` handles every pre-existing script unmodified.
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
- **Future TXv5 convergence:** Should a Version 5 core transaction encoding (compact headers, fractional satoshis/CashTokens) activate later, v5 transactions can adopt the exact same two-subtree Merkle-root extension framework—setting `L_0 = HASH256(v5_core_body)` and encoding TXv5's `Detached Signatures` cleanly as a typed witness leaf alongside `W_pq_sigs`. Conversely, if TXv5 activates first, `NW_migrations` and `W_pq_sigs` can be layered as Merkle-root appendices atop the v5 core body.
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
    - Refactored the protocol from contract/CashTokens plumbing into a pure consensus key-migration layer (`OP_CRYPTOCOMMIT`, prunable `0`-satoshi `OP_CRYPTOMIGRATE`, and fixed 112-byte `migrations_db` records with `rev*.dat` reorg undo) using canonical `(commit_height, commit_txid, commit_vout)` strict-ratchet ordering and native block-height challenge windows (updated to 3 / 12 / 24–36 months per feedback) evaluated at spend time.
    - Eliminated the Path A / Path B split, CashTokens NFTs, TXID unpacking, `1-in-2-out` pre-commit shape restrictions, and challenge bonds; all script types (P2PK, P2PKH, multisig, covenants, and `OP_CHECKDATASIG` oracles) now share one uniform `OP_*SIG` lookup rule.
    - Introduced a generalized `nVersion = 5` Merkle-root transaction extension format with domain-separated hashing (`0x00` leaves, `0x01` internal nodes with `0x00..00` odd padding, `0x02` top root, constant 2-hash SPV proof for `L_0`), retaining valid legacy signatures in `scriptSig`, placing public-key update chains in `NW_migrations`, and placing per-invocation `(old_pk_hash, digest)` CHIP-2026-06 PQ signatures in `W_pq_sigs` (triggered only when a deprecated `OP_*SIG` evaluates `TRUE`, with `pq_sighash` committing to `appendix_nw_root` or `HASH256(chain_bytes)` under `SIGHASH_ANYONECANPAY`, plus uniqueness and mandatory-consumption anti-malleation rules).
    - Added Evaluation of Alternatives comparing against CHIP-2025-01 (TXv5) detached signatures and read-only inputs, and updated title to *CHIP-2026-12: Post-Quantum Key Migration (PQKM) for Bitcoin Cash (BCH)*.
- **v0.2 – 2026-12-04**
    - Unified migration targets onto 32-byte P2SH32 (`target_p2sh32_hash`), adding Script SPHINCS+ P2SH32 and Quantumroot vault support, multi-commitment target hedging, and CHIP-2026-06 v0.2 hybrid-key compatibility.
- **v0.1 – 2026-12-04**
    - Initial CHIP draft superseding the April 2026 concept paper, introducing signature-authenticated 34-byte bare P2S pre-commitments, immutable birth-height ratchet ordering, strict Path A / Path B partitioning, and cross-chain BTC/BCH provenance analysis.

## Copyright

This document is placed in the public domain / MIT-0.
