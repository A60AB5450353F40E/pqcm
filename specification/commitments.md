# PQKM Specification: Advance Commitments (`OP_CRYPTOCOMMIT`)

        Document: specification/commitments.md
        Parent CHIP: CHIP-2026-12_PQKM (v0.4 WIP)
        PQR Alignment: CHIP-2026-12_PQR Steps 3–5
        Status: Draft (Candidate Phase 1 Specification)
        Last Edit Date: 2026-12-17

> **Draft status — do not create real commitments yet:** No opcode byte,
> signing-mode template, or recovery derivation path in this document is
> finalized. Users MUST NOT publish real mainnet commitments in reliance on
> this draft until all gates in [Section 7](#7-phase-1-freeze-gates-and-test-vectors)
> are satisfied and this warning is removed.

## 1. Purpose and Modular Scope

This document defines the **semantic contract**, **cryptographic construction**,
and **on-chain output format** for advance migration commitments in
`CHIP-2026-12_PQKM`.

Advance commitments are the most time-sensitive component of Bitcoin Cash's
post-quantum readiness strategy: on-chain timestamp age cannot be backdated,
and commitments created years ahead of a cryptographic breakthrough establish a
long-lived backward-compatibility obligation for the ecosystem. Accordingly,
this specification is deliberately decoupled from:

- Consensus migration-database internals (`specification/migration-state.md`),
- Tick-normalized waiting-period constants (`specification/challenge-windows.md`),
- Spend-time transaction envelopes and detached witness formats
  (`extensions/transaction-format.md`, `extensions/detached-signatures.md`), and
- Selection of permanent post-quantum signature schemes (`CHIP-2026-06`).

An advance commitment created under a finalized version of this specification
is intended to remain interpretable and honorably enforceable decades later,
even if the eventual consensus database, challenge parameters, or transaction
container evolve significantly.

The key words `MUST`, `MUST NOT`, `SHOULD`, `SHOULD NOT`, and `MAY` in this
document are to be interpreted as described in RFC 2119.

---

## 2. The Semantic Contract (`SC-1`–`SC-10`)

Before any byte-level format is frozen, stakeholders and wallet developers must
share an exact understanding of **what an advance commitment authorizes and
what it does not**. The ten clauses below define that semantic contract.

### SC-1. Scope of Migration Identity

An advance commitment applies to a single **migration identity**, defined as
`source_pk_hash = SHA256(source_pk)`, where `source_pk` is the exact complete
serialized public-key element supplied to a covered signature operation
(`OP_CHECKSIG`, `OP_CHECKMULTISIG`, `OP_CHECKDATASIG`, and their `VERIFY`
variants).

- Distinct serialized public-key elements are distinct migration identities
  even if they share underlying cryptographic material (for example, a 33-byte
  compressed `secp256k1` key and a 65-byte uncompressed encoding of the same
  curve point).
- Commitments are **key-level**, not output-level, address-level, or
  contract-level.

### SC-2. Intended Replacement Authorization

By signing and anchoring a valid commitment for `(source_pk, target_pk_hash)`,
the signing authority of `source_pk` authorizes future consensus migration
rules—once activated and once the commitment is revealed and eligible—to
substitute the authorization policy of `target_pk` (where
`SHA256(target_pk) == target_pk_hash`) wherever `source_pk` is evaluated by a
covered signature operation.

- Revealing a commitment does **not** transfer BCH or CashTokens and does not
  modify any UTXO's locking bytecode.
- The replacement authority applies to both existing and subsequently created
  outputs referencing `source_pk`, subject to all remaining script conditions
  and timelocks on those outputs.

### SC-3. Meaning of Historical Priority

Each valid commitment output confirmed on the Bitcoin Cash blockchain acquires
an immutable priority tuple determined by its creation outpoint:

```text
Priority(C) = (commit_height, commit_txid, commit_vout)
```

where `commit_height` is the raw block height of the block containing the
commitment output, `commit_txid` is the creating transaction's TXID compared in
standard BCH CTOR / `arith_uint256` ascending order (equivalent to
lexicographical ascending order of the standard RPC display-hex string, i.e.,
comparing raw 32-byte `HASH256` bytes from index `31` down to `0`), and
`commit_vout` is the output index.

- Commitment `A` has strictly higher priority than commitment `B` (`A < B`) iff
  `Priority(A) < Priority(B)` lexicographically.
- Raw block height establishes chronological ordering; target-time durations
  (such as commitment maturity and challenge windows) are evaluated separately
  in `CHIP-2025-03` ticks.

### SC-4. Indefinite Eligibility and Supersession

Commitment validity and supersession eligibility have **no expiration date**
and **no universal migration deadline**.

- A valid commitment with strictly higher priority (`A < B`) may supersede a
  registered lower-priority record `B` for the same `source_pk_hash` at any
  future height after activation, even after `B`'s waiting period has elapsed.
- Supersession affects only future signature evaluations (starting at the
  subsequent block's snapshot) for remaining unspent holdings. It **never**
  reverses completed transactions.
- Waiting-period completion establishes spend eligibility under the currently
  registered record—not permanent finality of that migration record.

### SC-5. Distinction Between Commitment and Revocation

Publishing an advance commitment does **not** revoke `source_pk`, does **not**
disable ordinary spending under `source_pk`, and does **not** freeze or lock
protected funds.

- Ordinary spending authority under `source_pk` remains unaffected until
  migration rules are active and a reveal for `source_pk_hash` confirms (or a
  separately activated consensus rule restricts a compromised signature
  scheme).
- Commitment authentication (`OP_CRYPTOCOMMIT`) itself remains independently
  evaluable against `source_pk`'s original authorization policy even after
  ordinary spends under `source_pk` are migrated or restricted (`R18`),
  allowing earlier-commitment supersession and chained remigration.

### SC-6. Confidential Intermediate ("Staging") Keys

A commitment MAY target `target_pk_hash = SHA256(staging_pk)` where
`staging_pk` is a fresh, never-exposed public key of a currently standard
scheme (such as `secp256k1`) rather than a finalized post-quantum key.

- Because `staging_pk` is hidden behind SHA-256 at both commit time and reveal
  time, and `OP_CRYPTOCOMMIT` remains exempt from scheme deprecation (`SC-5`),
  a holder can later anchor a second commitment `staging_pk -> pq_pk` targeting
  any active post-quantum authorization policy.
- **Confidentiality invariant:** A staging key provides scheme-independent
  quantum preparation only while `staging_pk` remains undisclosed. Wallets MUST
  treat staging keys as confidential cryptographic material (hardened
  derivation, excluded from watch-only `xpub` exports, never reused as ordinary
  receiving addresses).

### SC-7. Independence of Compound Authorization Identities

Every compound public-key element (such as a `CHIP-2026-06` `secp256k1 +
SLH-DSA-SHA2-128s` hybrid key) is an **indivisible migration identity**.

- A commitment for a standalone component key has zero effect on any compound
  identity containing that component, and vice versa.
- Authorizing a commitment for a compound identity MUST satisfy that identity's
  complete authorization policy (for example, both legs of an `AND` hybrid).

### SC-8. Network Applicability and Consensus Independence

Commitments constructed under this specification use explicit Bitcoin Cash
domain separation distinguishing mainnet (`"BCH-CRYPTO-MIGRATE-v1"` and
`"BCH-CRYPTO-COMMIT-v1"`) from non-mainnet test networks
(`"BCH-TEST-CRYPTO-MIGRATE-v1"` and `"BCH-TEST-CRYPTO-COMMIT-v1"`).

- A commitment authorizes key migration strictly on Bitcoin Cash.
- Because commitments do not bind a UTXO outpoint, separating mainnet and
  non-mainnet domain tags prevents a commitment revealed on a test network
  (e.g., chipnet or testnet4) from being replayed onto mainnet if a user
  inadvertently reuses a mainnet key during testing.
- Bitcoin Cash consensus remains strictly independent of external blockchains.
  Any future cross-chain interoperability (such as compatible signing conventions
  or optional re-anchoring of commitments from BTC) MUST require explicit user
  intent and MUST NOT cause a signature intended exclusively for another
  network to silently alter Bitcoin Cash spending authority.

### SC-9. Required Recovery Material

Because the on-chain commitment `C` hashes the exact serialized byte string
`sig_payload`, exercising a commitment later requires reconstructing the
**exact byte tuple**:

```text
(source_pk, secret, target_pk_hash, sig_payload)
```

together with control of the private key material corresponding to `target_pk`.
Semantic equivalence of a re-generated signature is **not** sufficient.

- Wallets MUST adhere to either the **seed-recoverable profile** (standardized
  hardened derivation and verified byte-identical deterministic signing) or the
  **backup-recoverable profile** (standardized encrypted backup of the exact
  preimage tuple), as specified in `wallet/derivation.md` and
  `wallet/recovery.md`.
- Before Phase 1 rollout, independent wallet implementations MUST demonstrate
  end-to-end discovery, reconstruction, and control of `target_pk` using only
  the profile's documented backup material.

### SC-10. Pre-Activation Security Boundaries and Limitations

Until consensus migration rules (Phase 2 / PQR Step 7) are activated on the
Bitcoin Cash network:

- **Social alignment is non-binding:** Directional stakeholder support for
  honoring a finalized commitment standard provides coordination confidence,
  not a binding consensus guarantee.
- **Pre-activation unspendability:** `OP_CRYPTOCOMMIT` outputs are
  consensus-invalid to spend prior to Phase 2 activation and remain in the
  UTXO set.
- **No protection against ordinary legacy spends:** An unrevealed commitment
  does not prevent an adversary who compromises `source_pk` from executing an
  ordinary legacy spend while legacy spending remains permitted.
- **Liveness and monitoring:** Exercising historical priority after activation
  depends on retaining recovery material, detecting competing reveals, funding
  reveal transactions, and obtaining block confirmation within applicable
  challenge periods.

---

## 3. Cryptographic Commitment Construction

### 3.1 Encoding Primitives

- `CompactSize(n)`: Bitcoin's canonical minimal variable-length unsigned
  integer encoding. Non-minimal encodings are consensus-invalid.
- `varbytes(x)`: `CompactSize(len(x)) || x`, where `len(x)` is the byte length
  of byte string `x`.
- `SHA256(x)`: Single SHA-256 digest (32 bytes).
- `HASH256(x)`: Double SHA-256 digest, `SHA256(SHA256(x))` (32 bytes).
- `||`: Byte-string concatenation.
- ASCII domain strings are encoded as exact UTF-8/ASCII bytes without null
  terminators.

### 3.2 Inputs

A commitment is constructed locally from four components:

1. **`source_pk`** (byte string): The exact canonical serialized public-key
   element being protected:
   - For legacy `secp256k1`: a `STRICTENC` 33-byte compressed (`0x02`/`0x03`)
     or 65-byte uncompressed (`0x04`) public key.
   - For `CHIP-2026-06` and future registry schemes: the exact canonical atomic
     or compound public-key element recognized by consensus at reveal time,
     whether active or deprecated (for example, 66-byte compressed or 98-byte
     uncompressed `secp256k1 + SLH-DSA-SHA2-128s` launch hybrids).
   - *Reveal delivery size note:* While `varbytes` imposes no intrinsic
     byte-length ceiling on `source_pk` or `sig_payload`, revealing via
     standard `scriptSig` is subject to BCH's `10,000`-byte VM element and
     script size limits (`CHIP-2021-05`), which comfortably accommodate
     `secp256k1` and `CHIP-2026-06` launch hybrids (~8.1 KB total `scriptSig`).
2. **`secret`** (exact 32 bytes): A high-entropy 32-byte blinding secret known
   only to the holder. Prevents offline linking of `C` to `source_pk` or
   `target_pk_hash`. For HD wallets, `secret` MUST be derived from a dedicated
   hardened path (`wallet/derivation.md`), never from a non-hardened `xpriv`
   combined with a child key.
3. **`target_pk_hash`** (exact 32 bytes): `SHA256(target_pk)`, where
   `target_pk` is the serialized replacement public-key element.
   - MUST satisfy `target_pk_hash != SHA256(source_pk)` (preventing self-loop
     bricking at reveal time).
   - *Wallet safety warning:* Because `target_pk` itself is not disclosed at
     commit time or reveal time, committing a corrupted `target_pk_hash` will
     silently brick recovery once revealed. Wallets MUST derive `target_pk`
     deterministically or verify possession of `target_pk` locally before
     signing `m`.
4. **`sig_payload`** (byte string, `len >= 1`): `sig_mode || sigma`, where
   `sig_mode` is a 1-byte consensus mode selector and `sigma` is a valid
   signature produced by the signing authority of `source_pk` according to
   [Section 4](#4-candidate-signing-modes-sig_mode).

### 3.3 Domain-Separated Digests

Select the network domain-separation tags according to whether the target
network is Bitcoin Cash mainnet or any non-mainnet test network (`testnet3`,
`testnet4`, `chipnet`, `scalenet`, `regtest`):

| Network Class | MIGRATE_TAG | COMMIT_TAG |
| --- | --- | --- |
| Mainnet | BCH-CRYPTO-MIGRATE-v1 | BCH-CRYPTO-COMMIT-v1 |
| Non-mainnet (testnet / chipnet / regtest) | BCH-TEST-CRYPTO-MIGRATE-v1 | BCH-TEST-CRYPTO-COMMIT-v1 |

Compute the 32-byte migration message digest `m` and the 32-byte on-chain
commitment hash `C` (note that `m` is computed identically for all `sig_mode`
values):

```text
m = SHA256(
      MIGRATE_TAG
   || varbytes(source_pk)
   || secret
   || target_pk_hash
)

sig_payload = sig_mode || sigma

C = SHA256(
      COMMIT_TAG
   || varbytes(source_pk)
   || secret
   || target_pk_hash
   || varbytes(sig_payload)
)
```

---

## 4. Candidate Signing Modes (`sig_mode`)

Because `C` cryptographically pins the exact bytes of `sig_payload`, third
parties cannot malleate `sig_payload` at reveal time. Accordingly,
`OP_CRYPTOCOMMIT` relaxes `LOW_S` enforcement on ECDSA signatures in all
`secp256k1` modes (while still requiring structurally valid BIP-66 strict DER
encodings for `0x00`/`0x02` and valid curve scalars `r, s in [1, n - 1]` for
`0x01`), preventing legacy signers that emit high-S signatures from producing
unspendable commitments.

Unrecognized `sig_mode` values—or pairing `0x01`/`0x02` with a non-`secp256k1`
`source_pk`—are consensus-invalid at reveal time.

| sig_mode | Status | Target Signer Class | Allowed source_pk |
| --- | --- | --- | --- |
| 0x00 | Baseline candidate | Software wallets, modern HW signers, PQ/hybrid remigrations | secp256k1 and CHIP-2026-06 schemes |
| 0x01 | Legacy compatibility candidate | Hardware/software wallets supporting Bitcoin Signed Message | secp256k1 only |
| 0x02 | Experimental candidate | Immutable TX-only hardware wallets and HSMs | secp256k1 only |

### 4.1 `sig_mode = 0x00` — Raw-Digest Signature (Baseline Candidate)

`sigma` signs the raw 32-byte digest `m` directly with **no additional SHA-256
pre-hash** and **no trailing sighash-type byte**:

- **Legacy `secp256k1` (`33B` or `65B`):**
  - `len(sigma) == 0` MUST be rejected.
  - If `len(sigma) == 64`: parsed and verified as a BCH Schnorr signature over
    `m`.
  - Otherwise: parsed and verified as a BIP-66 strict DER ECDSA signature over
    `m`, with high-S permitted (`LOW_S` not enforced).
  - *Implementer note:* ECDSA signers emitting `0x00` SHOULD verify that the
    resulting DER signature does not happen to have `len(sigma) == 64` (which
    consensus dispatches as Schnorr; probability `~2^-47`), retrying with a
    documented deterministic counter or preferring Schnorr.
- **`CHIP-2026-06` atomic or compound keys:**
  - Verified using the scheme's canonical data-signature encoding (`CHIP-2026-06`
    v0.3 Section 2–3) directly over raw 32-byte `m` with no trailing sighash
    byte.
  - For the launch `secp256k1 + SLH-DSA-SHA2-128s` compound policy:
    `sigma = frame(secp_sig) || slh_sig[7856]`, where `secp_sig` verifies `m`
    (64B Schnorr, or strict DER ECDSA with high-S permitted under
    `OP_CRYPTOCOMMIT`'s uniform `LOW_S` relaxation) and `slh_sig` verifies
    `0x00 || 0x00 || m` under FIPS 205 pure `slh_verify` (empty context). Both
    legs MUST verify.

### 4.2 `sig_mode = 0x01` — Bitcoin Signed Message (Legacy Compatibility Candidate)

Permitted only when `source_pk` is a `STRICTENC` 33-byte or 65-byte
`secp256k1` key.

1. Format the ASCII payload (86 bytes / `0x56` on mainnet; 91 bytes / `0x5b` on
   non-mainnet):

   ```text
   msg_text = MIGRATE_TAG || ":" || lowercase_hex(m)
   ```

   where `lowercase_hex(m)` is the 64-byte lowercase hexadecimal encoding
   (`0-9`, `a-f`) of `m` in raw byte order (`m[0] .. m[31]`).
2. Compute the legacy Bitcoin Signed Message digest:

   ```text
   d_msg = HASH256(
             0x18 || "Bitcoin Signed Message:\n"
          || CompactSize(len(msg_text)) || msg_text
   )
   ```

3. `sigma` MUST be an exact 65-byte recoverable ECDSA signature
   `header (1B) || r (32B BE) || s (32B BE)` satisfying:
   - `r in [1, n - 1]` and `s in [1, n - 1]` (rejecting zero or overflowed
     scalars; high-S permitted).
   - If `len(source_pk) == 65` (uncompressed): `header in [27, 30]`.
   - If `len(source_pk) == 33` (compressed): `header in [31, 34]`.
   - SegWit headers (`35..42`) and all other header values are rejected.
   - Public-key recovery from `(d_msg, recid = (header - 27) mod 4, r, s)` with
     compression flag `(header >= 31)` MUST succeed and produce the exact byte
     string `source_pk`.

### 4.3 `sig_mode = 0x02` — Deterministic Virtual Transaction (Experimental Candidate)

Permitted only when `source_pk` is a `STRICTENC` 33-byte or 65-byte
`secp256k1` key. Intended for immutable transaction-only hardware wallets and
HSMs that lack `signmessage` but can sign BCH `SIGHASH_ALL | SIGHASH_FORKID`
(`0x41`) P2PKH transactions while authenticating `HASH256(prev_tx)`.

`sigma` MUST be non-empty and end with trailing sighash byte `0x41`
(`SIGHASH_ALL | SIGHASH_FORKID`); any empty `sigma` or other trailing byte MUST
be rejected. Let `raw_sig = sigma[0 .. len(sigma) - 2]`. If
`len(raw_sig) == 64` (`len(sigma) == 65`), `raw_sig` is verified as a BCH
Schnorr signature; otherwise it is verified as a BIP-66 strict DER ECDSA
signature with high-S permitted (as in `0x00`, ECDSA signers SHOULD avoid
64-byte DER encodings). `raw_sig` verifies the BIP-143
`SIGHASH_ALL | SIGHASH_FORKID` digest of a deterministic, provably unmineable
two-transaction pair `(virtual_prev_tx, virtual_tx)` reconstructed at reveal
time from `(source_pk, m, target_pk_hash)`:

- **`virtual_prev_tx` (common structure):**
  - `nVersion = 1` (`0x01000000`)
  - 1 input: `prev_txid = 0x00 * 32`, `prev_vout = 0x00000000` (neither a valid
    regular outpoint nor a coinbase `0xffffffff`, so provably unmineable on BCH
    and BTC), `scriptSig = pushdata(MIGRATE_TAG || m)` — a single direct
    push-data opcode `(len(MIGRATE_TAG) + 32)` followed by `MIGRATE_TAG || m`
    (`0x35 || "BCH-CRYPTO-MIGRATE-v1" || m`, 54 bytes / `CompactSize` `0x36` on
    mainnet; `0x3a || "BCH-TEST-CRYPTO-MIGRATE-v1" || m`, 59 bytes /
    `CompactSize` `0x3b` on non-mainnet), `nSequence = 0xffffffff`.
  - 1 output: `value = V_in` (`uint64 LE`),
    `scriptPubKey = P2PKH(source_pk)` (`OP_DUP OP_HASH160 0x14 <HASH160(source_pk)> OP_EQUALVERIFY OP_CHECKSIG`).
  - `nLockTime = 0`.

  Embedding `m` rather than raw `secret` in `virtual_prev_tx` binds the exact
  serialized `source_pk`, `secret`, `target_pk_hash`, and `MIGRATE_TAG` under
  SHA-256 across all signing modes while avoiding exposure of raw `secret` to
  transport layers carrying `virtual_prev_tx` to a hardware signer.

- **`virtual_tx` — Two Experimental Templates (exactly one—or neither—to be
  frozen prior to Phase 1):**
  - **Template A (`OP_RETURN`, minimal):** `nVersion = 1` (`0x01000000`);
    `V_in = 1000` sats; 1 input spending `HASH256(virtual_prev_tx):0`
    (`nSequence = 0xffffffff`); 1 output with `value = 0` and
    `scriptPubKey = OP_RETURN 0x20 <target_pk_hash>`; `nLockTime = 0`.
  - **Template B (Two-output P2PKH, firmware-tolerant):** `nVersion = 1`
    (`0x01000000`); `V_in = 20300` sats; 1 input spending
    `HASH256(virtual_prev_tx):0` (`nSequence = 0xffffffff`); 2 outputs of
    `10000` sats each (standard ~1.5% / 300-sat fee):
    - `vout[0]`: `P2PKH` paying `target_pk_hash[0..19]` (20 bytes).
    - `vout[1]`: `P2PKH` paying `target_pk_hash[20..31] || (0x00 * 8)` (20 bytes).
    `nLockTime = 0`.

Both templates sign with `scriptCode = P2PKH(source_pk)` and `value = V_in`.
Template B exists specifically because many legacy hardware firmwares reject
100%-fee transactions or sole 0-satoshi `OP_RETURN` outputs. Device validation
results—including confirmation that target firmwares accept
`prev_txid = 0x00 * 32, prev_vout = 0x00000000` inside `virtual_prev_tx`—MUST
be recorded in `wallet/hardware-signers.md` before freezing `0x02`.

---

## 5. On-Chain Pre-Commitment Output Format (`OP_CRYPTOCOMMIT`)

### 5.1 Opcode Reservation

`OP_CRYPTOCOMMIT` MUST be assigned from the disabled/unassigned opcode space
(codepoint `TBD_1`), explicitly **excluding** `OP_NOP4`–`OP_NOP10` (which are
anyone-can-spend prior to activation) as well as `OP_VERIF`/`OP_VERNOTIF`.
Prior to Phase 2 activation, executing `OP_CRYPTOCOMMIT` MUST remain
consensus-invalid so anchored commitments cannot be swept by miners while
remaining standard to create as bare P2S outputs.

Node maintainers and CHIP authors MUST preserve the assigned `TBD_1` byte
across all intervening upgrades once Phase 1 freezes.

### 5.2 Exact Output Shape

A valid pre-commitment UTXO MUST satisfy both of the following:

1. **No CashTokens:** `token_data == none`.
2. **Exact 34-byte bare P2S locking bytecode:**

```text
0x20 <32-byte C> OP_CRYPTOCOMMIT
```

- Under `CHIP-2024-12` (P2S, active since May 2026), 34-byte bare P2S outputs
  are standard to relay and mine without any consensus upgrade.
- Because the locking script does not begin with `OP_RETURN`, full nodes insert
  the output into the UTXO set (`chainstate`) with its exact creation height
  `Coin::nHeight`, establishing `Priority(C)` (`SC-3`) automatically.
- No restrictions are imposed on the creating transaction's other inputs or
  outputs; a single transaction MAY anchor multiple commitments.

### 5.3 Funding, Privacy, and Multiple-Commitment Rules

- **Minimal dust funding (anti-MEV rule):** At BCH's standard 1 sat/byte dust
  formula (`3 * (output_size + 148)`), a 43-byte serialized output (`8B value +
  1B len + 34B script`) has a relay dust threshold of `573` satoshis (consensus
  allows any `value >= 0`). Because `sig_payload` does not bind reveal-time
  change outputs (so a miner observing the reveal could otherwise drop any
  change output and capture excess UTXO value as fees), wallets MUST fund
  `OP_CRYPTOCOMMIT` outputs strictly at minimal dust (~573–1,000 satoshis) and
  treat the entire UTXO value as forfeited to miner fees at reveal time. Reveal
  transaction fees and any new insertion burn (`MIN_MIGRATION_INSERT_BURN`)
  MUST be funded by a separate
  signed input at index `k != i`.
- **Unlinkable funding:** Wallets MUST NOT fund a pre-commitment output by
  spending from an unexposed `P2PKH` or `P2SH` key that the commitment is
  meant to protect, as doing so exposes `source_pk` on-chain and breaks
  commitment privacy.
- **Multiple commitments (hedging):** Because every commitment is independent
  and blinded by its own `secret`, a holder MAY anchor multiple commitments for
  the same `source_pk` targeting different replacement keys over time (for
  example, an early staging-key commitment in Phase 1 and a later PQ commitment
  after `CHIP-2026-06` activates). Note that under `SC-3`/`SC-4`, once an older
  commitment is revealed, younger unrevealed commitments for the same
  `source_pk` can no longer supersede it; transitioning onward uses a chained
  commitment from `target_pk`.

---

## 6. Confidential Staging-Key Workflow (Summary)

To prepare in Phase 1 before post-quantum key encodings or `CHIP-2026-06`
policies finalize:

1. Derive a confidential, single-purpose `staging_secp_pk` and 32-byte `secret`
   under the dedicated hardened namespace defined in `wallet/derivation.md`
   (coordinating with `m/20561'`).
2. Compute `target_pk_hash = SHA256(staging_secp_pk)` and anchor the 34-byte
   `OP_CRYPTOCOMMIT` output (`Priority = H1`).
3. Keep `staging_secp_pk` strictly confidential—never publish it on-chain,
   never export its parent `xpub` to watch-only wallets, and never reuse it as a
   receiving address.
4. Once a terminal PQ policy is active (either proactively or following a
   cryptographic breakthrough, even after standalone `secp256k1` spending is
   restricted):
   - Anchor hop 2 (`staging_secp_pk -> SHA256(pq_pk)`) at height `H2` targeting
     an active terminal PQ policy (valid because `OP_CRYPTOCOMMIT` is exempt
     under `SC-5` / `R18`), and allow it to mature (`COMMIT_MATURITY_TICKS =
     60000`). Hop 2 may be anchored before or alongside revealing hop 1.
   - Reveal hop 1 (`source_pk -> SHA256(staging_secp_pk)`), winning the
     priority ratchet against any post-breakthrough commitment (`H1 < H2`)
     while `staging_secp_pk` remains hidden behind SHA-256.
   - Reveal hop 2 (`staging_secp_pk -> SHA256(pq_pk)`) at height `H_rev2`.
     **Anti-front-running invariant:** because hop 1 never discloses
     `staging_secp_pk`, hop 2 confirms and matures at `H2 < H_rev2` before
     `staging_secp_pk` ever appears on-chain; even a real-time CRQC deriving
     `staging_secp_pk`'s private key from the hop-2 reveal can only create a
     strictly lower-priority commitment (`H_adv >= H_rev2 > H2`).
   - Once the applicable challenge periods for the chain complete, spend via
     `source_pk -> staging_secp_pk -> pq_pk`.

---

## 7. Phase 1 Freeze Gates and Test Vectors

This specification MUST NOT be declared frozen for mainnet wallet rollout until
all of the following gates are completed:

1. **Opcode byte assigned:** Exact codepoint `TBD_1` reserved for
   `OP_CRYPTOCOMMIT` with consensus across major BCH node implementations
   (BCHN, Knuth, peers) and bare-P2S relay verified across implementations.
2. **Domain-separation & signing modes frozen:** Mainnet/non-mainnet domain
   tags ratified; `sig_mode = 0x00`, `0x01`, and (if retained) a single `0x02`
   virtual-transaction template frozen with published device test results in
   `wallet/hardware-signers.md`.
3. **Wallet derivation & recovery finalized:** `wallet/derivation.md` and
   `wallet/recovery.md` complete, covering both seed-recoverable and
   backup-recoverable profiles, staging-key confidentiality, and encrypted
   backup format.
4. **Normative test vectors published (`vectors/commitments.json`):**
   Covering at minimum:
   - Compressed (33B) and uncompressed (65B) `secp256k1` `source_pk`,
   - `CHIP-2026-06` compressed (66B) and uncompressed (98B) compound `source_pk`,
   - `sig_mode = 0x00` (Schnorr, low-S DER, high-S DER, and hybrid),
   - `sig_mode = 0x01` (headers `27..34`, high-S, and rejected SegWit headers),
   - `sig_mode = 0x02` (complete serialized `virtual_prev_tx`, `virtual_tx`,
     BIP-143 sighash, and `sigma`),
   - Mainnet vs. non-mainnet (`BCH-TEST-*`) domain-separation vectors across all retained `sig_mode` values,
   - Negative cases (`target_pk_hash == SHA256(source_pk)`, invalid `sig_mode`,
     `0x01`/`0x02` paired with non-`secp256k1`, non-minimal `CompactSize`), and
   - Priority ordering tie-breakers (`commit_height`, CTOR `commit_txid`,
     `commit_vout`).
   Every vector MUST publish intermediate values (`m`, `sig_payload`, `C`, and
   exact 34-byte `scriptPubKey`).
5. **Cross-wallet restoration demonstrated:** At least two independent wallet
   implementations pass end-to-end creation, indexed discovery, preimage
   reconstruction, and `target_pk` control tests for both recovery profiles.
6. **Directional ecosystem alignment:** Public alignment statements under
   `CHIP-2026-12_PQR` supporting future recognition of the finalized commitment
   standard in principle.
