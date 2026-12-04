# CHIP-2026-12: Quantum-Resistant Bitcoin Cash (A Challenge-Based Transition Protocol)

        Title: CHIP-2026-12: Quantum-Resistant Bitcoin Cash (A Challenge-Based Transition Protocol)
        First Submission Date: 2026-12-04
        Owner: bitcoincashautist
        Type: Technical
        Layer: Consensus
        Version: 0.1
        Status: Draft
        Last Edit Date: 2026-12-04
        Dependencies: CHIP-2026-06 (Post-Quantum and Hybrid Signatures)

## Summary

This proposal specifies a challenge-based cryptographic transition protocol enabling Bitcoin Cash (BCH) users to securely migrate funds from compromised signature schemes (primarily secp256k1 ECDSA/Schnorr after the emergence of a Cryptographically Relevant Quantum Computer, or CRQC) to post-quantum (PQ) or newer signature schemes without forfeiting unmoved legacy coins or breaking existing smart-contract covenants.

Users anchor unlinkable, signature-authenticated pre-commitments on-chain today via a minimal 34-byte Pay-to-Script (P2S) output using a reserved opcode (`OP_CRYPTOCOMMIT`). Upon consensus restriction of a vulnerable signature scheme, spends are strictly partitioned into two paths:

- **Direct UTXO Challenge** for legacy P2PK and P2PKH outputs, routing 100% of satoshis and CashTokens through a visible on-chain challenge window where strictly older commitments displace newer ones via an immutable height/TXID ratchet.
- **Per-Key Bonded Challenge and Transaction Appendix** for P2S and P2SH scripts (including bare/P2SH multisig and arbitrary DeFi covenants), upgrading an aged commitment into a reusable Finalized Credential NFT that authorizes covenant-preserving spends with zero per-spend delay.

Because commitments are generic over the CHIP-2026-06 signature registry, the same mechanism supports arbitrary future remigrations if any post-quantum scheme is later broken.

## Motivation

### The Quantum Threat and Limitations of Prior Proposals

Bitcoin Cash relies on ECDSA and Schnorr signatures over the secp256k1 elliptic curve. Shor's algorithm running on a sufficiently capable CRQC recovers private keys from exposed public keys in polynomial time, threatening:

- **P2PK outputs**, where the public key is exposed in the locking bytecode from creation.
- **Reused or spent-from P2PKH outputs**, where the public key was revealed on BCH or on another chain sharing the pre-fork UTXO set (such as BTC).
- **P2S and P2SH scripts** (including multisig and covenants) whose locking bytecode or prior spends expose secp256k1 public keys.

Stewart et al. (2018) proposed a commit-delay-reveal scheme allowing holders of unexposed P2PKH outputs to migrate safely after Q-day. However, commit-delay-reveal executes immediately upon reveal: if an adversary derives an exposed public key and reveals first, the legitimate owner's funds are permanently lost. Furthermore, naive consensus freezes either confiscate dormant coins outright or leave legacy covenants unspendable.

### User Personas and Goals

Different cohorts of BCH holders have distinct operational needs:

- **Active users** should migrate directly to stateless PQ addresses (CHIP-2026-06) or hash-based vaults (such as Quantumroot) prior to Q-day.
- **Dormant, air-gapped, or tax-sensitive holders** wish to leave legacy UTXOs untouched while acquiring cheap, unlinkable cryptographic insurance that preserves ownership priority even if Q-day arrives unexpectedly.
- **Late-reacting users** benefit from consensus-enforced spend restrictions and herd-immunity deterrence created by the pool of unlinkable commitments.
- **Covenant and multisig participants** require a transition path that preserves strict transaction-shape invariants (such as `OP_TXINPUTCOUNT` and `OP_OUTPUTBYTECODE`) and does not require all signers to coordinate pre-quantum.

### Cryptographic Agility Beyond secp256k1

Standardizing a one-off secp256k1 rescue would leave the network unprepared if a future post-quantum daily-driver scheme (for example, a lattice- or isogeny-based candidate added to the CHIP-2026-06 registry) suffers a classical or quantum cryptanalytic break. By parameterizing commitments over arbitrary `(source_scheme, target_scheme)` pairs, this CHIP establishes a permanent, hash-security-anchored fallback mechanism using conservative hash-based schemes (such as SLH-DSA / SPHINCS+) as a durable cryptographic bunker.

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
- Break the active target signature scheme (e.g., FIPS 205 SLH-DSA / SPHINCS+ under CHIP-2026-06).

Note that RIPEMD-160 provides only ~80-bit quantum preimage resistance under Grover's algorithm. Accordingly, all new cryptographic commitments and key identifiers in this proposal use SHA-256 exclusively.

## Protocol Overview

The protocol operates across two deployment phases and four logical stages:

1. **Pre-Activation (Immediate, upon opcode reservation):** Users and wallets construct and publish 34-byte bare P2S pre-commitments (`<32-byte C> OP_CRYPTOCOMMIT`) on mainnet. Commitments remain provably unspendable and accumulate immutable on-chain age (`Coin::nHeight`).
2. **Post-Activation (Upon deprecation of a signature scheme):**
    - **Reveal:** Spending a mature pre-commitment UTXO proves knowledge of the preimage and pre-committed signature, minting an immutable **Reveal Credential NFT** whose `category_id` equals `TXID(T_pre)`.
    - **Challenge:** Spend attempts on deprecated-scheme UTXOs route through either the **Direct UTXO Challenge** (P2PK/P2PKH) or the **Per-Key Bonded Challenge** (P2S/P2SH). Anyone holding or referencing a strictly older Reveal Credential NFT for the same `source_pk` displaces the incumbent and extends the window.
    - **Finalize / Spend:** Surviving Direct Challenges transfer 100% of value and tokens to the winner's bare PQ lock. Surviving Bonded Challenges mint a **Finalized Credential NFT** that authorizes covenant-compatible spends via the **Transaction Appendix**.

## Technical Specification

### 1. Reserved Opcode and Birth-Height Primitive

This CHIP reserves two consensus opcodes from the disabled/unassigned opcode space (explicitly **not** `OP_NOP4`–`OP_NOP10`, which are spendable by miners prior to activation):

- `OP_CRYPTOCOMMIT` (opcode byte `TBD_1`): Consensus-invalid to execute prior to protocol activation. Under CHIP-2024-12 (P2S), outputs containing `OP_CRYPTOCOMMIT` up to 201 bytes are standard to relay and mine, and because they do not begin with `OP_RETURN`, every full node inserts them into the UTXO set with their exact creation height `Coin::nHeight`.
- `OP_UTXOBIRTHHEIGHT` (opcode byte `TBD_2`): Unary script introspection opcode. Consumes an input index `i` from the stack and pushes `inputs[i].utxo.nHeight` as a script integer. To guarantee 0-conf and reorg safety, `OP_UTXOBIRTHHEIGHT` fails script evaluation if the referenced UTXO is unconfirmed or has fewer than `MATURITY_FLOOR = 100` confirmations (`tip_height - utxo.nHeight < 100`), matching Bitcoin Cash coinbase maturity semantics.

### 2. Commitment Construction (Pre-Activation)

Let `source_pk` be the exact serialized public key bytes being protected:

- For legacy secp256k1: the exact 33-byte compressed or 65-byte uncompressed public key as used in the target locking script (removing ambiguity between 2009–2012 uncompressed P2PK keys and modern compressed P2PKH keys).
- For CHIP-2026-06 schemes: the exact scheme-prefixed public key byte string.

Let `target_pk` be a public key belonging to an active, non-deprecated CHIP-2026-06 stateless PQ (or hybrid) signature scheme, and let:

$$
\text{source\_pk\_hash} = \text{SHA256}(\text{source\_pk})
$$

$$
\text{target\_pk\_hash} = \text{SHA256}(\text{target\_pk})
$$

Let `secret` be a 32-byte high-entropy secret known only to the owner. For HD wallets, `secret` SHOULD be derived deterministically from the master seed or a dedicated hardened derivation path (never from a non-hardened `xpriv` concatenated with a child private key, which would allow `xpriv` recovery if `xpub` leaks and the child key is quantum-cracked). Signing MUST use deterministic nonce generation (e.g., RFC 6979 for ECDSA/Schnorr) so the entire commitment is seed-recoverable without separate backup state.

To prevent **pre-quantum commitment squatting** (where an adversary scrapes exposed public keys before Q-day and pre-commits dust to accumulate fake pre-quantum age), the commitment MUST embed a signature $\sigma$ created by `source_sk` at commitment time:

$$
m = \text{SHA256}(\text{"BCH-CRYPTO-MIGRATE-v1"} \parallel \text{varint}(|\text{source\_pk}|) \parallel \text{source\_pk} \parallel \text{secret} \parallel \text{target\_pk\_hash})
$$

$$
\sigma = \text{Sign}_{\text{source\_scheme}}(\text{source\_sk}, m)
$$

$$
C = \text{SHA256}(\text{varint}(|\text{source\_pk}|) \parallel \text{source\_pk} \parallel \text{secret} \parallel \text{target\_pk\_hash} \parallel \text{varint}(|\sigma|) \parallel \sigma)
$$

For offline and legacy hardware wallet compatibility, implementations MAY optionally support a secondary domain tag `"BCH-CRYPTO-MIGRATE-MSG-v1"` framing `m` inside the standard Bitcoin Signed Message digest, verified identically at Reveal time.

Because $\sigma$ is hashed inside $C$ alongside 32 bytes of `secret`, $C$ is completely unlinkable to `source_pk` prior to Reveal, yet no pre-quantum adversary without `source_sk` can construct a valid commitment.

### 3. Canonical Pre-Commitment Transaction (`T_pre`)

To guarantee CashTokens genesis capability, compact byte-level TXID unpacking, and bounded stack validation, every valid pre-commitment transaction `T_pre` MUST conform strictly to the following canonical shape:

- `vin_count == 1`, with `scriptSig.length <= 200` bytes (ensuring `T_pre` fits easily within BCH Script stack limits for TXID unpacking).
- `vout_count == 2`, with **neither output carrying CashTokens** (no `0xef` token prefix).
- `vout[0]` MUST carry dust (or more) satoshis and the exact 34-byte bare P2S locking bytecode:

```text
0x20 <32-byte C> OP_CRYPTOCOMMIT
```

- `vout[1]` is an ordinary untokenized output (typically change back to the funding wallet, which need not share any on-chain link with `source_pk`).

Any `T_pre` deviating from this exact `1-in-2-out` tokenless shape is rejected during Reveal / TXID-unpacking verification.

### 4. Reveal Phase and Credential NFT Format

After protocol activation and once `T_pre:0` reaches maturity (`tip_height - birth_height >= 100`), anyone possessing `(source_pk, secret, target_pk_hash, sigma)` may spend `T_pre:0` in a Reveal transaction `T_reveal`.

Evaluating `OP_CRYPTOCOMMIT` on input `i` enforces the following consensus rules:

1. **Maturity and Birth Height:** Reads `birth_height = inputs[i].utxo.nHeight` and verifies `tip_height - birth_height >= 100`.
2. **Preimage Verification:** Pops `(source_pk, secret, target_pk_hash, sigma)` from the unlocking script, recomputes $m$ and $C$, and verifies `C == committed_C`.
3. **Signature Verification:** Verifies `sigma` over digest `m` under `source_pk` using the scheme's verification rules (accepting both ECDSA and Schnorr for legacy secp256k1 keys, or the corresponding CHIP-2026-06 verifier for remigrations).
4. **Canonical Genesis NFT Enforcement (Anti-Front-Running):** Enforces strict output structure on `T_reveal` so that even if a QCA front-runs `T_reveal` in the post-quantum mempool, the QCA can only execute the owner's exact Reveal:
    - `tx.outputs.length <= 2`.
    - `outputs[0]` carries a CashTokens genesis NFT with `category_id == inputs[i].outpoint.txid` (requiring `inputs[i].outpoint.vout == 0`), `capability == none` (immutable, 32-byte category field with no capability byte), and `fungible_amount == 0`.
    - `outputs[0]` carries the exact 72-byte fixed-width NFT commitment (well within CHIP-2024-12's 128-byte token commitment limit):

| Offset | Field | Size | Encoding |
| --- | --- | --- | --- |
| 0 | birth_height | 4 bytes | uint32 little-endian, equal to T_pre:0 Coin::nHeight |
| 4 | source_pk_hash | 32 bytes | SHA256(source_pk) |
| 36 | target_pk_hash | 32 bytes | SHA256(target_pk) |
| 68 | survived_blocks | 4 bytes | uint32 little-endian, set to 0 at Reveal |

    - `outputs[0]` locking bytecode MUST be the canonical 39-byte bare P2S PQ lock:

```text
0x20 <32-byte target_pk_hash> OP_SWAP OP_DUP OP_SHA256 OP_ROT OP_EQUALVERIFY OP_CHECKSIG
```

    - If `outputs[1]` exists, it MUST carry no CashTokens (`token_category == empty`).

Because the Reveal NFT is immutable, unalterable, and locked to `target_pk_hash`, no QCA can burn the pre-commitment, forge `birth_height`, mint a duplicate credential, or hijack `target_pk_hash`.

### 5. Canonical Ratchet Ordering and Challenge Window Rules

All challenges comparing two valid Reveal Credential NFTs $A$ and $B$ for the same `source_pk_hash` use a strict, immutable total order:

$$
A \prec B \iff (A.\text{birth\_height} < B.\text{birth\_height}) \lor (A.\text{birth\_height} = B.\text{birth\_height} \land A.\text{category\_id} < B.\text{category\_id})
$$

where `category_id` is compared lexicographically as an unsigned 256-bit integer.

- **Strict ratchet:** Only a credential $A \prec B$ (strictly older) may displace incumbent $B$. Ties favor the incumbent.
- **Bounded window extension:** When a challenge opens at block height `H_start` with initial window $W$, the deadline is `deadline = H_start + W`. Whenever a strictly older credential displaces the incumbent at block height `H_chal`, the deadline updates to:

$$
\text{deadline}' = \max(\text{deadline},\ H_{\text{chal}} + W_{\text{reset}})
$$

where $W_{\text{reset}} = 4320$ blocks (~1 month). Because `max()` is non-stackable, an attacker cannot self-ratchet multiple commitments to extend the deadline indefinitely, while any late contention guarantees at least one full month for an even older commitment to respond.

- **Variable Initial Window $W(h_{\text{utxo}})$:** The required challenge window scales with the target UTXO's creation height $h_{\text{utxo}}$ (read via `Coin::nHeight` / `OP_UTXOBIRTHHEIGHT`), establishing a first-in-last-out (FILO) throttle against fast-clock quantum harvesting:

| Target UTXO Age Class | Creation Height Range | Initial Window W | Rationale |
| --- | --- | --- | --- |
| Ancient (2009-2012) | height <= 214000 | 52560 blocks (~12 months) | High likelihood of deep cold storage or inheritance |
| Dormant (>2 years old at activation) | 214000 < height <= H_act - 105120 | 26280 blocks (~6 months) | Inactive holders need substantial reaction time |
| Recently active | height > H_act - 105120 | 12960 blocks (~3 months) | Active holders monitor alerts promptly |

Exact height thresholds and window constants are configurable prior to consensus lock-in.

### 6. Strict Partition of Deprecated-Scheme Spends

When consensus marks a signature scheme `S` (initially secp256k1 ECDSA/Schnorr) as **deprecated**, ordinary direct spends verifying a public key of scheme `S` are disabled and strictly partitioned into two mutually exclusive paths.

#### Path A: Direct UTXO Challenge (P2PK and P2PKH Only)

Legacy P2PK and P2PKH outputs MUST migrate exclusively via the Direct UTXO Challenge. A Per-Key Finalized Credential (Path B) is explicitly **invalid** for spending P2PK or P2PKH outputs; this strict partition ensures cold-storage holders always receive a visible on-chain alarm on their actual UTXO before funds can move.

1. **Initiation:** Spending a deprecated P2PK or P2PKH UTXO at input `i`:
    - MUST reference (read-only, via the Transaction Appendix) an unspent, authentic Reveal Credential NFT whose `source_pk_hash == SHA256(source_pk)` matches the P2PK public key or P2PKH `HASH160(source_pk)`.
    - MUST preserve **100% of the input's satoshis and CashTokens** in `outputs[i]` (transaction fees MUST be paid by separate external funding input(s), preventing miners or attackers from draining UTXO value into fees).
    - Locks `outputs[i]` into a consensus-enforced **Direct Challenge UTXO** storing: `(utxo_birth_height, source_pk_hash, incumbent_birth_height, incumbent_category_id, incumbent_target_pk_hash, deadline)`.
    - Note: No external BCH bond is required to initiate or defend Path A, as the target UTXO itself is unique and cannot be Sybil-duplicated.
2. **Displacement:** While `tip_height < deadline`, **anyone** (including permissionless watchtowers) may spend the Direct Challenge UTXO by providing a read-only reference to an unspent Reveal Credential NFT for the same `source_pk_hash` satisfying `(challenger.birth_height, challenger.category_id) < (incumbent.birth_height, incumbent.category_id)`. Consensus enforces 100% value/token preservation, updates the incumbent fields, and sets `deadline = max(deadline, tip_height + 4320)`.
3. **Finalization:** Once `tip_height >= deadline`, anyone may finalize the Direct Challenge UTXO, transferring 100% of satoshis and CashTokens directly to the winning credential's 39-byte bare P2S PQ lock:

```text
0x20 <32-byte incumbent_target_pk_hash> OP_SWAP OP_DUP OP_SHA256 OP_ROT OP_EQUALVERIFY OP_CHECKSIG
```

#### Path B: Per-Key Bonded Challenge and Transaction Appendix (P2S and P2SH)

P2S and P2SH scripts (including bare multisig, P2SH multisig, and stateful CashTokens covenants) frequently constrain `OP_TXINPUTCOUNT`, `OP_OUTPUTBYTECODE`, and token balances. Redirecting such UTXOs into a Challenge contract would break covenant invariants. Path B resolves this by running a bonded challenge **per public key** and authorizing subsequent covenant spends via a legacy-invisible **Transaction Appendix**.

1. **Bonded Challenge Initiation:** Any party opens a Per-Key Bonded Challenge UTXO for a `source_pk_hash` by locking a forfeitable BCH bond (`>= MIN_CHALLENGE_BOND`, e.g., `1 BCH`, or tiered by requested `target_window` such as 3, 6, or 12 months) and attaching a read-only reference to a valid Reveal Credential NFT for `source_pk_hash`. The Challenge UTXO records `(source_pk_hash, incumbent_birth_height, incumbent_category_id, incumbent_target_pk_hash, target_window, start_height, deadline, bond_amount)`.
2. **Permissionless Watchtower Displacement:** While `tip_height < deadline`, anyone presenting a read-only reference to a strictly older unspent Reveal Credential NFT for `source_pk_hash` displaces the incumbent **without posting a new bond**:
    - 50% of the displaced incumbent's forfeited bond is paid immediately to an output chosen by the challenger/watchtower (creating a self-funding, permissionless defense market for any exposed key whose owner revealed early).
    - 50% of the displaced bond is provably burned (`OP_RETURN`) or locked to the new incumbent's `target_pk_hash`, ensuring an attacker loses capital on every self-ratchet attempt.
    - If a new bond is posted by the challenger (or retained from the winning portion), the challenge continues with `deadline = max(deadline, tip_height + 4320)`.
3. **Finalization into Finalized Credential NFT:** Once `tip_height >= deadline`, the Bonded Challenge UTXO finalizes:
    - Returns the surviving bond to the winning `target_pk_hash` (or initiator if unchallenged).
    - Mints an immutable **Finalized Credential NFT** (authenticated by consensus genesis from the Challenge UTXO) with the same 72-byte commitment structure, setting `survived_blocks = tip_height - start_height` (at least `target_window`), locked to `<32-byte target_pk_hash> ... OP_CHECKSIG` plus the revocation branch below.
4. **Proactive Key Rotation and Older-Commitment Revocation:**
    - **Owner rotation:** The holder of `target_pk` may spend their Finalized Credential NFT to produce a replacement Finalized Credential NFT with a new `target_pk_hash` (e.g., migrating from SPHINCS+ to a lighter future CHIP-2026-06 scheme) while preserving `birth_height`, `source_pk_hash`, and `survived_blocks`.
    - **Older-commitment revocation:** Anyone presenting a read-only reference to an unspent Reveal Credential NFT for the same `source_pk_hash` with strictly smaller `(birth_height, category_id)` may spend and burn a Finalized Credential NFT. Because Transaction Appendix references require the referenced Finalized Credential UTXO to be **unspent**, spending it atomically revokes the attacker's authorization across all future covenant/multisig transactions.

### 7. Transaction Appendix Format and Validation Locality

To preserve single-transaction validation locality and 100% backward compatibility with existing covenants, this CHIP introduces a new transaction version (`nVersion = 3`, or extension to the proposed txv5 format) that appends a trailing **PQ Authorization Appendix** serialized after `nLockTime`:

```text
[Standard Transaction: nVersion | vin | vout | nLockTime]
[Appendix Marker: 0x01]
[Appendix Count: varint N]
[Appendix Entries 0..N-1]:
    - entry_type (1 byte):
        0x01 = Read-Only Reveal NFT Reference (for Path A/B Challenges)
        0x02 = Read-Only Finalized Credential + PQ Signature (for Path B Spends)
    - outpoint (36 bytes): txid (32B) || vout (4B)
    - [if entry_type == 0x01]: optional T_pre raw bytes (for Script TXID unpacking)
    - [if entry_type == 0x02]: target_pk (varbytes) || target_sig (varbytes)
```

**Consensus validation rules for the Appendix:**

1. **Legacy Introspection Isolation:** Existing script introspection opcodes (`OP_TXINPUTCOUNT`, `OP_TXOUTPUTCOUNT`, `OP_OUTPOINTTXHASH`, `OP_OUTPUTBYTECODE`, etc.) inspect only the standard `vin` and `vout` vectors and remain completely oblivious to the Appendix.
2. **Unspent Read-Only Check:** Every `outpoint` referenced in the Appendix MUST exist as an unspent UTXO in the active UTXO set (or an output created earlier in the same block) and is **not** consumed by the transaction. Multiple parallel transactions in the same block or mempool may reference the same Credential NFT with zero UTXO contention.
3. **Deprecated `OP_CHECKSIG` / `OP_CHECKMULTISIG` Binding:** During execution of any P2S or P2SH input, whenever `OP_CHECKSIG`, `OP_CHECKSIGVERIFY`, `OP_CHECKMULTISIG`, or `OP_CHECKMULTISIGVERIFY` validates a public key `source_pk` belonging to a deprecated scheme:
    - The legacy signature check runs as normal (preserving existing script stack semantics and covenant logic).
    - Consensus additionally requires a matching `entry_type == 0x02` entry in the Appendix such that:
        - The referenced unspent UTXO is a valid Finalized Credential NFT with `source_pk_hash == SHA256(source_pk)`.
        - `credential.survived_blocks >= W(current_input.utxo.nHeight)`.
        - `SHA256(entry.target_pk) == credential.target_pk_hash`.
        - `entry.target_pk` belongs to an active, non-deprecated CHIP-2026-06 scheme.
        - `CHIP-2026-06 Verify(entry.target_sig, entry.target_pk, sighash_pq)` succeeds, where `sighash_pq` commits to the full standard transaction (`SIGHASH_ALL`) plus the `outpoint` list of the Appendix (preventing signature replay or third-party malleability).
4. **Multisig Compatibility Without Pre-Quantum Coordination:** In an $m$-of-$n$ multisig (bare or P2SH), each signer commits independently for their own `source_pk`. When spending post-activation, whichever $m$ signers participate simply attach their $m$ respective `entry_type == 0x02` Appendix entries. Lost keys among the remaining $n - m$ signers do not block migration.

### 8. TXID Unpacking for Script-Level Verification

Even though consensus validates `OP_CRYPTOCOMMIT` at Reveal time, any contract or light verifier inspecting a Reveal Credential NFT (`category_id = TXID(T_pre)`) can independently verify its authenticity via TXID unpacking:

1. Verify `HASH256(T_pre_bytes) == credential_nft.tokenCategory` and `credential_nft.nftCapability == none`.
2. Parse `T_pre_bytes` strictly from byte 0 (never via substring search):
    - Skip 4-byte `nVersion`.
    - Verify `vin_count == 0x01`.
    - Skip 36-byte prevout, read `scriptSig_len` (requiring `< 0xfd` and `<= 200`), skip `scriptSig_len` bytes, skip 4-byte `nSequence`.
    - Verify `vout_count == 0x02`.
    - Skip 8-byte `vout[0].value`, verify `vout[0].scriptPubKey_len == 0x22` (34 bytes), and verify `vout[0].scriptPubKey` begins with `0x20` and ends with `OP_CRYPTOCOMMIT` (which simultaneously proves `vout[0]` carries no `0xef` token prefix).

### 9. Arbitrary Future Remigrations (Zero Chaining)

Suppose a user migrates a legacy covenant from `secp256k1` to a future lightweight CHIP-2026-06 scheme `Scheme_X` via Finalized Credential #1 (`secp256k1 -> Scheme_X`), and years later `Scheme_X` is broken and deprecated by consensus:

1. Because the user also anchored an aged 34-byte pre-commitment from `Scheme_X -> SPHINCS+`, the user completes a Path B Per-Key Bonded Challenge for their `Scheme_X` key, obtaining Finalized Credential #2 (`Scheme_X -> SPHINCS+`).
2. The user spends **Finalized Credential #1**—attaching Finalized Credential #2 in the Transaction Appendix to satisfy Credential #1's now-deprecated `Scheme_X` lock—and rotates Credential #1's `target_pk_hash` directly to `SPHINCS+`.
3. All subsequent spends of the original legacy covenant require only **one** Appendix entry (the rotated Credential #1). Credentials never form unbounded chains.

## Security Analysis

### Pre-Quantum Security

Because $\sigma$ signs a domain-separated digest of `(source_pk, secret, target_pk_hash)` and is hashed inside $C$, no adversary lacking `source_sk` can create a valid pre-commitment before Q-day. Pre-quantum commitment squatting against exposed P2PK or reused P2PKH keys is computationally infeasible. Furthermore, because `OP_CRYPTOCOMMIT` is a consensus-failing opcode pre-activation, commitments cannot be accidentally spent or swept by miners.

### Post-Quantum Security and Deterrence

Once a CRQC exists:

- **Unexposed P2PKH:** The public key remains hidden behind `HASH160` until spend time. An honest owner with an aged commitment wins immediately; even an uncommitted owner can commit and age after Q-day because attackers cannot target an unknown public key.
- **Exposed keys with pre-quantum commitments:** Any post-quantum commitment generated by a QCA necessarily has a strictly greater `birth_height` than the owner's pre-quantum commitment. Under the immutable `(birth_height, category_id)` ratchet, the owner's older commitment strictly wins regardless of who reveals or initiates the challenge first.
- **Deterrence through uncertainty:** Because all `OP_CRYPTOCOMMIT` outputs are publicly visible in count yet cryptographically unlinkable to specific public keys, a QCA deciding whether to spend quantum compute cracking an exposed key cannot know whether an older pre-commitment exists. Combined with the forfeitable bond in Path B and the long FILO windows in Path A, the expected return on attacking exposed addresses drops sharply.

### Mempool Front-Running and Griefing Resistance

- **Reveal front-running:** `OP_CRYPTOCOMMIT` enforces exact genesis output structure, immutable NFT capability, and locking to `target_pk_hash`. Front-running a Reveal transaction only executes the owner's exact Reveal for them.
- **Last-block sniping:** Eliminated by comparing immutable `(birth_height, category_id)` rather than mutable relative age, paired with the `+1 month` bounded extension `max(deadline, tip + 4320)`.
- **Infinite window stacking:** Prevented because `max(deadline, tip + 4320)` cannot increase `deadline` beyond `tip + 4320` on any displacement, and once an honest pre-quantum commitment enters the ratchet, all post-quantum commitments are permanently locked out.
- **Fee-draining theft:** Prevented in Path A by mandating 100% satoshi and CashTokens preservation and requiring external funding inputs for fees.

## Provenance, Salvage, and Cross-Chain BTC/BCH Dynamics

### Cost Asymmetry and the Provenance Spectrum

Post-Q-day, valid secp256k1 signatures create bilateral plausible deniability: an original owner moving funds can claim to be a quantum salvager, and a salvager can claim to be the original owner. However, commitment age preserves an asymmetric economic signal:

- An original owner can publish a pre-quantum commitment for dust (~546 satoshis), whereas a QCA must first expend quantum computation after Q-day and can only produce a strictly younger post-quantum commitment.
- Coins migrated via pre-quantum commitments carry strong cryptographic provenance of original ownership. Coins migrated via unchallenged post-quantum commitments after surviving a 6–12 month FILO challenge window align with established legal principles of abandoned-property salvage, creating a graduated provenance spectrum rather than binary tainting:

| Commitment Birth Time | Challenge Outcome | Provenance Signal |
| --- | --- | --- |
| Years pre-quantum | Unchallenged or won | Very likely original owner |
| Months pre-quantum | Unchallenged or won | Likely original owner |
| Post-quantum | Unchallenged after full window | Plausible abandoned-coin salvage |
| Post-quantum | Challenged and won | Demonstrated priority over competing salvagers |

### Cross-Chain Impact on Pre-Fork Coins (BTC/BCH)

For pre-fork UTXOs (2009–2017) existing on both BTC and BCH, if BTC adopts no transition mechanism and remains first-come-first-served, BTC harvests may subsidize a QCA's key-derivation cost. Two critical cross-chain effects follow:

1. **BCH protection remains intact for committed owners:** Because $\sigma$ is required inside $C$, a BTC-subsidized QCA still cannot pre-commit on BCH prior to cracking the key, so honest pre-quantum BCH commitments always win on BCH.
2. **BCH commitments as cross-chain legal evidence against BTC theft:**
    - Prior to reveal, unlinkable BCH commitments deter BTC salvagers who cannot verify whether a pre-fork key has been abandoned.
    - If a salvager sweeps a pre-fork UTXO on BTC, the original owner can reveal their pre-quantum BCH commitment (`birth_height < Q-day`, containing $\sigma$ anchored in BCH PoW). This breaks bilateral plausible deniability asymmetrically in the owner's favor, providing timestamped cryptographic proof of pre-Q-day control and non-abandonment to courts, exchanges, and counterparties.
    - Owners of already-exposed 2009–2012 P2PK keys—who sacrifice no privacy by revealing `source_pk`—can even **commit and publicly reveal on BCH pre-Q-day** without moving their BTC or BCH, establishing a verifiable public non-abandonment notice that good-faith salvagers can inspect beforehand.
    - Consequently, even BTC-only holders can purchase unlinkable, PoW-timestamped cryptographic ownership insurance for 546 satoshis of BCH dust.

## Deployment Roadmap

This proposal fits into a four-phase quantum readiness roadmap for Bitcoin Cash:

1. **Phase 1 — Stateless PQ Target (CHIP-2026-06):** Activate the `OP_CHECKSIG` signature registry with a conservative hash-based scheme (FIPS 205 SLH-DSA / SPHINCS+) as a reliable migration bunker.
2. **Phase 2 — Opcode Reservation and Pre-Commitment Rollout (Immediate):** Reserve `OP_CRYPTOCOMMIT` and standardize the 34-byte bare P2S commitment format so wallets and cold-storage users can begin aging commitments immediately—before any deprecation fork is scheduled.
3. **Phase 3 — Protocol Activation (Pre-Q-Day or Emergency Upgrade):** Activate `OP_CRYPTOCOMMIT` Reveal rules, `OP_UTXOBIRTHHEIGHT`, Transaction Appendix validation, and deprecation restrictions on secp256k1 spends (with a recommended 12+ month advance notice period where feasible).
4. **Phase 4 — Post-Quantum Optimization and Agility:** Add lighter stateless schemes to the CHIP-2026-06 registry as cryptanalysis matures; users seamlessly rotate migrated UTXOs and Finalized Credential NFTs out of the SPHINCS+ bunker, while retaining `OP_CRYPTOCOMMIT` as permanent insurance against any future cryptographic break.

## Risks and Trade-Offs

- **Liquidity delay during transition:** All deprecated P2PK/P2PKH spends incur a 3–12 month challenge window, and P2S/P2SH keys incur a one-time bonded challenge window before resuming instant covenant spends.
- **UTXO set growth from pre-commitments:** Each pre-commitment adds one 34-byte UTXO to the UTXO set until revealed. Because one pre-commitment protects all UTXOs sharing a public key (and requires a real fee-paying transaction), UTXO bloat is bounded and economically self-limiting.
- **Per-key challenge monitoring (Path B):** Unlike Path A, where the target UTXO moves visibly on-chain, Path B challenges occur on a separate bonded UTXO. Mitigations include wallet/explorer indexing by `source_pk_hash`, proactive reveal of already-exposed keys, the 50% watchtower bond-bounty market, and the older-commitment revocation branch on Finalized Credential NFTs.
- **Opcode reservation coordination:** Because `OP_CRYPTOCOMMIT` outputs are created prior to full protocol activation, node maintainers and CHIP authors MUST preserve the reserved opcode byte across intervening annual upgrades.

## References

- Stewart, I., Ilie, D., Zamyatin, A., Werner, S., Torshizi, M.F., & Knottenbelt, W.J. (2018). *Committing to Quantum Resistance: A Slow Defence for Bitcoin against a Fast Quantum Computing Attack*. IACR Cryptology ePrint Archive, 2018/213. [IACR ePrint 2018/213](https://eprint.iacr.org/2018/213)
- Dreyzehner, J. (2024–2025). *CHIP-2024-12 P2S: Pay to Script*. [Bitcoin Cash Research](https://bitcoincashresearch.org/t/chip-2024-12-p2s-pay-to-script/1451)
- Dreyzehner, J. (2025). *Quantumroot: Quantum-Secure Vaults for Bitcoin Cash*. [Quantumroot Blog](https://blog.bitjson.com/quantumroot/)
- mainnet_pat & bitcoincashautist (2026). *CHIP-2026-06: Post-Quantum and Hybrid Signatures*. [Bitcoin Cash Research](https://bitcoincashresearch.org/t/chip-2026-06-post-quantum-and-hybrid-signatures/1864)
- Google Quantum AI (2026). *Securing Elliptic Curve Cryptocurrencies against Quantum Vulnerabilities: Resource Estimates and Mitigations*. [Whitepaper PDF](https://quantumai.google/static/site-assets/downloads/cryptocurrency-whitepaper.pdf)
- bitcoincashautist (2023). *Quantum-resistant One-time-use Lock*. [Bitcoin Cash Research](https://bitcoincashresearch.org/t/quantum-resistant-one-time-use-lock/1197)

## Copyright

This document is placed in the public domain.
Any code / procedure is MIT-0.
