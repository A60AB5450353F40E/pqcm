# PQKM Specification: Advance Commitments (`OP_CRYPTOCOMMIT`)

        Document: specification/commitments.md
        Parent CHIP: CHIP-2026-12_PQKM (v0.4 WIP)
        PQR Alignment: CHIP-2026-12_PQR Steps 3–5
        Status: Active Research
        Last Edit Date: 2026-12-19

> **Active Research — neither a Draft nor a Proposed CHIP; do not create real
> commitments yet:** This document is in an **Active Research** stage, prior to
> formal Draft or Proposed CHIP status. No opcode byte, signing-mode template,
> or recovery derivation path in this document is finalized. Users MUST NOT
> publish real mainnet commitments in reliance on this material until all gates
> in [Section 7](#7-phase-1-freeze-gates-and-test-vectors) are satisfied and
> this warning is removed.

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
`source_pk_hash = SHA384(source_pk)`, where `source_pk` is the exact complete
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
`SHA384(target_pk) == target_pk_hash`) wherever `source_pk` is evaluated by a
covered signature operation.

- Revealing a commitment does **not** transfer BCH or CashTokens and does not
  modify any UTXO's locking bytecode.
- The replacement authority applies to both existing and subsequently created
  outputs referencing `source_pk`, subject to all remaining script conditions
  and timelocks on those outputs.
- **Explicit authorization intent:** A valid migration signature constitutes
  authorization of a potentially permanent replacement of signing authority,
  not merely proof of possession of `source_pk`. Wallets and signing devices
  MUST treat migration authorization as a distinct high-impact operation.
  Cryptographic domain separation prevents accidental ambiguity between
  independently domain-separated protocols, but does not protect against
  unrestricted signing interfaces capable of issuing signatures over arbitrary
  attacker-selected messages or digests (such as unconstrained
  `OP_CHECKDATASIG` oracles).

### SC-3. Meaning of Historical Priority

Each valid commitment output `O = (commit_txid, commit_vout)` confirmed on the
Bitcoin Cash blockchain acquires an immutable priority tuple determined by its
creation outpoint:

```text
Priority(O) = (commit_height, commit_txid, commit_vout)
```

where `commit_height` is the raw block height of the block containing the
commitment output, `commit_txid` is the creating transaction's TXID compared in
standard BCH CTOR / `arith_uint256` ascending order (equivalent to
lexicographical ascending order of the standard RPC display-hex string, i.e.,
comparing raw 32-byte `HASH256` bytes from index `31` down to `0`), and
`commit_vout` is the output index.

- Commitment output `A` has strictly higher priority than commitment output `B`
  (`A < B`) iff `Priority(A) < Priority(B)` lexicographically.
- Multiple commitment outputs MAY contain the same commitment digest `C`. Each
  such output independently acquires its own priority and maturity. Copying a
  commitment digest does not confer knowledge of its opening or alter the
  authorized migration target. Wallet discovery MUST return all matching
  commitment outputs rather than selecting an arbitrary match.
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

A commitment MAY target `target_pk_hash = SHA384(staging_pk)` where
`staging_pk` is a fresh, never-exposed public key of a currently standard
scheme (such as `secp256k1`) rather than a finalized post-quantum key.

- Because `staging_pk` is hidden behind SHA-384 at both commit time and reveal
  time, and `OP_CRYPTOCOMMIT` remains exempt from scheme deprecation (`SC-5`),
  a holder can later anchor a second commitment `staging_pk -> pq_pk` targeting
  any active post-quantum authorization policy.
- **Confidentiality invariant:** A staging key provides scheme-independent
  quantum preparation only while its public key remains computationally
  undisclosed. Until the onward commitment has confirmed and matured, wallets
  MUST treat the staging public key, its private key, and any derivation
  material or signing transcripts sufficient to reconstruct that public key
  (including extended public keys, descriptors, recoverable signatures,
  external proof-of-possession transcripts, and telemetry) as confidential
  cryptographic material. Staging keys MUST NOT be included in ordinary
  watch-only exports, reused as receiving addresses, or exposed through
  external proof-of-possession or signing workflows.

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
`sig_payload`, revealing a commitment later requires reconstructing the **exact
byte tuple**:

```text
(source_pk, secret, target_pk_hash, sig_payload)
```

Semantic equivalence of a re-generated signature is **not** sufficient.

- **Separation of reveal and spending authority:** Possession of the target
  private key is not independently required to publish a valid reveal (enabling
  delegated publication, third-party fee sponsorship, and offline terminal
  keys). Successful recovery of spending authority additionally requires
  control of the applicable terminal authorization policy, or sufficient
  recovery material to establish a valid onward migration to such a policy.
- **Confidentiality of unrevealed preimages:** Wallets MUST treat unrevealed
  commitment preimages as confidential because their disclosure permits third
  parties to trigger migration and its associated liquidity interruption.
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
- `SHA384(x)`: Single SHA-384 digest (48 bytes).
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
2. **`secret`** (exact 48 bytes): A high-entropy 48-byte blinding secret known
   only to the holder. Prevents offline linking of `C` to `source_pk` or
   `target_pk_hash`. For HD wallets, `secret` MUST be derived from a dedicated
   hardened path (`wallet/derivation.md`), never from a non-hardened `xpriv`
   combined with a child key.
3. **`target_pk_hash`** (exact 48 bytes): `SHA384(target_pk)`, where
   `target_pk` is the serialized replacement public-key element.
   - MUST satisfy `target_pk_hash != SHA384(source_pk)` (preventing self-loop
     bricking at reveal time).
   - *Wallet safety warning:* Because `target_pk` itself is not disclosed at
     commit time or reveal time, committing a corrupted `target_pk_hash` will
     silently brick recovery once revealed. Wallets MUST derive `target_pk`
     deterministically or verify possession of `target_pk` locally before
     signing `m`.
4. **`sig_payload`** (byte string, `len >= 2`): `sig_mode || sigma`, where
   `sig_mode` is a 1-byte consensus mode selector and `sigma` is a non-empty
   valid signature produced by the signing authority of `source_pk` according to
   [Section 4](#4-candidate-signing-modes-sig_mode).

### 3.3 Domain-Separated Digests

Select the network domain-separation tags according to whether the target
network is Bitcoin Cash mainnet or any non-mainnet test network (`testnet3`,
`testnet4`, `chipnet`, `scalenet`, `regtest`):

| Network Class | MIGRATE_TAG | COMMIT_TAG |
| --- | --- | --- |
| Mainnet | BCH-CRYPTO-MIGRATE-v1 | BCH-CRYPTO-COMMIT-v1 |
| Non-mainnet (testnet / chipnet / regtest) | BCH-TEST-CRYPTO-MIGRATE-v1 | BCH-TEST-CRYPTO-COMMIT-v1 |

Non-mainnet networks share a single testing domain; this specification does not
provide replay separation between individual non-mainnet networks.

Compute the 48-byte migration message `m` and the 48-byte on-chain
commitment hash `C` (note that `m` is computed identically for all `sig_mode`
values):

```text
m = SHA384(
      MIGRATE_TAG
   || varbytes(source_pk)
   || secret
   || target_pk_hash
)

sig_payload = sig_mode || sigma

C = SHA384(
      COMMIT_TAG
   || varbytes(source_pk)
   || secret
   || target_pk_hash
   || varbytes(sig_payload)
)
```

### 3.4 Hash Function Selection and Long-Term Security

PQKM uses SHA-384 uniformly for the migration message (`m`), historical
commitment digests (`C`), and migration identities (`source_pk_hash`,
`target_pk_hash`), paired with a 48-byte `secret`. SHA-256 appears only inside
scheme-specific legacy verification (`secp256k1` `SHA-256(m)`, `sig_mode = 0x01`
Bitcoin Signed Message, and `sig_mode = 0x02` BIP-143 sighash).

- **Eliminating historical bottlenecks:** Advance commitments may be published
  decades before migration becomes necessary. Their original cryptographic
  binding cannot subsequently be strengthened without publishing a new
  commitment and forfeiting the original historical priority. Selecting SHA-384
  across `m`, `C`, `source_pk_hash`, and `target_pk_hash`—together with a
  48-byte `secret`—ensures early commitments do not become a 256-bit security
  bottleneck if Bitcoin Cash adopts wider hashes or higher-category signature
  schemes before migration is needed, while allowing uniform comparison and
  successive remigration without hash-width conversion.
- **Quantum security margins:** Under idealized generic quantum algorithms,
  SHA-384 provides approximately 192 bits of single-target preimage resistance
  and 128 bits of collision resistance, and a 48-byte `secret` matches that
  192-bit generic quantum search margin, leaving ample headroom even under
  multi-target search across large populations of anonymous historical
  commitments. These estimates describe generic primitive security margins and
  do not constitute an end-to-end security rating for the protocol.
- **Unified `OP_CHECKDATASIG` scheme boundary:** Treating 48-byte `m` as the
  canonical message passed into the signature scheme aligns `sig_mode = 0x00`
  directly with Bitcoin Cash's `OP_CHECKSIG` / `OP_SIGHASH` / `OP_CHECKDATASIG`
  boundary (`CHIP-2026-06` v0.4). Legacy `secp256k1` applies `SHA-256(m)`
  internally (preserving 32-byte `secp256k1` signing APIs and fitting in a
  single 64-byte SHA-256 block), `SLH-DSA-SHA2-128s` consumes `m` directly
  inside FIPS 205 pure `slh_verify` (`0x00 || 0x00 || m`, still fitting in two
  64-byte blocks inside `H_msg`), and future Category 3/5 schemes receive a
  full 384-bit message without an unkeyed 256-bit pre-hash.
- **Digest width vs. hash-family agility:** Generic quantum search advantages
  motivate widening the SHA-2 digest without requiring replacement of the SHA-2
  family. Only structural cryptanalytic weakness against SHA-2 would warrant
  replacing the underlying hash family in a future versioned commitment format.
  No general-purpose `OP_SHA384` script opcode is required; `OP_CRYPTOCOMMIT`
  evaluates SHA-384 internally.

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

### 4.1 `sig_mode = 0x00` — Data-Message Signature (Baseline Candidate)

`sigma` signs the 48-byte canonical message `m` under Bitcoin Cash
`OP_CHECKDATASIG` semantics (with `LOW_S` relaxed on ECDSA and **no trailing
sighash-type byte**), where each scheme applies its own internal message
hashing to `m`:

- **Legacy `secp256k1` (`33B` or `65B`):**
  - `len(sigma) == 0` MUST be rejected.
  - Compute `d = SHA256(m)`.
  - If `len(sigma) == 64`: parsed and verified as a BCH Schnorr signature over
    `d`.
  - Otherwise: parsed and verified as a BIP-66 strict DER ECDSA signature over
    `d`, with high-S permitted (`LOW_S` not enforced).
  - *Implementer note:* ECDSA signers emitting `0x00` SHOULD verify that the
    resulting DER signature does not happen to have `len(sigma) == 64` (which
    consensus dispatches as Schnorr; a rare encoding collision), retrying with a
    documented deterministic counter or preferring Schnorr.
- **`CHIP-2026-06` atomic or compound keys:**
  - Verified using the scheme's canonical `OP_CHECKDATASIG` encoding and
    verification rules (`CHIP-2026-06` v0.4 Sections 2–3) directly over 48-byte
    `m` with no trailing sighash byte.
  - For the launch `secp256k1 + SLH-DSA-SHA2-128s` compound policy:
    `sigma = frame(secp_sig) || slh_sig[7856]`, where `secp_sig` verifies
    `SHA256(m)` (64B Schnorr, or strict DER ECDSA with high-S permitted under
    `OP_CRYPTOCOMMIT`'s uniform `LOW_S` relaxation) and `slh_sig` verifies
    `0x00 || 0x00 || m` under FIPS 205 pure `slh_verify` (empty context). Both
    legs MUST verify.

### 4.2 `sig_mode = 0x01` — Bitcoin Signed Message (Legacy Compatibility Candidate)

Permitted only when `source_pk` is a `STRICTENC` 33-byte or 65-byte
`secp256k1` key.

1. Format the ASCII payload (118 bytes / `0x76` on mainnet; 123 bytes / `0x7b`
   on non-mainnet):

   ```text
   msg_text = MIGRATE_TAG || ":" || lowercase_hex(m)
   ```

   where `lowercase_hex(m)` is the 96-byte lowercase hexadecimal encoding
   (`0-9`, `a-f`) of `m` in raw byte order (`m[0] .. m[47]`).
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

`sigma` MUST satisfy `len(sigma) >= 2` and end with trailing sighash byte
`0x41` (`SIGHASH_ALL | SIGHASH_FORKID`); any shorter `sigma` or other trailing
byte MUST be rejected. Let `raw_sig = sigma[0 .. len(sigma) - 2]`. If
`len(raw_sig) == 64` (`len(sigma) == 65`), `raw_sig` is verified as a BCH
Schnorr signature; otherwise it is verified as a BIP-66 strict DER ECDSA
signature with high-S permitted (as in `0x00`, ECDSA signers SHOULD avoid
64-byte DER encodings). `raw_sig` verifies the BIP-143
`SIGHASH_ALL | SIGHASH_FORKID` digest of a deterministic, computationally
unmineable two-transaction pair `(virtual_prev_tx, virtual_tx)` reconstructed
at reveal time from `(source_pk, m, target_pk_hash)`:

- **`virtual_prev_tx` (common structure):**
  - `nVersion = 1` (`0x01000000`)
  - 1 input: `prev_txid = 0x00 * 32`, `prev_vout = 0x00000000` (distinct from
    the coinbase null outpoint `0xffffffff` and computationally unmineable on
    BCH and BTC under `HASH256` preimage resistance),
    `scriptSig = pushdata(MIGRATE_TAG || m)` — a single direct
    push-data opcode `(len(MIGRATE_TAG) + 48)` followed by `MIGRATE_TAG || m`
    (`0x45 || "BCH-CRYPTO-MIGRATE-v1" || m`, 70 bytes / `CompactSize` `0x46` on
    mainnet; `0x4a || "BCH-TEST-CRYPTO-MIGRATE-v1" || m`, 75 bytes /
    `CompactSize` `0x4b` on non-mainnet), `nSequence = 0xffffffff`.
  - 1 output: `value = V_in` (`uint64 LE`),
    `scriptPubKey = P2PKH(source_pk)` (`OP_DUP OP_HASH160 0x14 <HASH160(source_pk)> OP_EQUALVERIFY OP_CHECKSIG`).
  - `nLockTime = 0`.

  Embedding `m` rather than raw `secret` in `virtual_prev_tx` binds the exact
  serialized `source_pk`, `secret`, `target_pk_hash`, and `MIGRATE_TAG` under
  SHA-384 across all signing modes while avoiding exposure of raw `secret` to
  transport layers carrying `virtual_prev_tx` to a hardware signer.

- **`virtual_tx` — Two Experimental Templates (exactly one—or neither—to be
  frozen prior to Phase 1):**
  For unsigned serialization, `virtual_tx.vin[0].scriptSig` is empty (`0x00`).
  - **Template A (`OP_RETURN`, minimal):** `nVersion = 1` (`0x01000000`);
    `V_in = 1000` sats; 1 input spending `HASH256(virtual_prev_tx):0`
    (`nSequence = 0xffffffff`); 1 output with `value = 0` and
    `scriptPubKey = OP_RETURN 0x30 <48-byte target_pk_hash>`; `nLockTime = 0`.
  - **Template B (Three-output P2PKH, firmware-tolerant):** `nVersion = 1`
    (`0x01000000`); `V_in = 30400` sats; 1 input spending
    `HASH256(virtual_prev_tx):0` (`nSequence = 0xffffffff`); 3 outputs of
    `10000` sats each (standard ~1.3% / 400-sat fee):
    - `vout[0]`: `P2PKH` paying `target_pk_hash[0..19]` (20 bytes).
    - `vout[1]`: `P2PKH` paying `target_pk_hash[20..39]` (20 bytes).
    - `vout[2]`: `P2PKH` paying `target_pk_hash[40..47] || (0x00 * 12)` (20 bytes).
    `nLockTime = 0`.

Both templates sign with `scriptCode = P2PKH(source_pk)` and `value = V_in`.
Template B exists specifically because many legacy hardware firmwares reject
100%-fee transactions or sole 0-satoshi `OP_RETURN` outputs. Device validation
results—including confirmation that target firmwares accept
`prev_txid = 0x00 * 32, prev_vout = 0x00000000` inside `virtual_prev_tx`, what
authorization prompt is displayed to the user, whether migration intent and
target binding can be verified independently of an untrusted host, and whether
deterministic recovery holds—MUST be recorded in `wallet/hardware-signers.md`
before freezing `0x02`. Neither template is guaranteed to qualify for Phase 1
even if cryptographically accepted by target firmwares; `sig_mode = 0x02` MAY
be omitted from Phase 1 if informed-authorization criteria are not satisfied.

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
2. **Exact 50-byte bare P2S locking bytecode:**

```text
0x30 <48-byte C> OP_CRYPTOCOMMIT
```

- Under `CHIP-2024-12` (P2S, active since May 2026), 50-byte bare P2S outputs
  are standard to relay and mine without any consensus upgrade (well within the
  201-byte bare P2S standardness limit).
- Because the locking script does not begin with `OP_RETURN`, full nodes insert
  the output into the UTXO set (`chainstate`) with its exact creation height
  `Coin::nHeight`, establishing `Priority(O)` (`SC-3`) automatically.
- No restrictions are imposed on the creating transaction's other inputs or
  outputs; a single transaction MAY anchor multiple commitments.

### 5.3 Funding, Privacy, and Multiple-Commitment Rules

- **Minimal dust funding (anti-MEV rule):** At BCH's standard 1 sat/byte dust
  formula (`3 * (output_size + 148)`), a 59-byte serialized output (`8B value +
  1B len + 50B script`) has a relay dust threshold of `621` satoshis (consensus
  allows any `value >= 0`). Because `sig_payload` does not bind
  reveal-transaction outputs, a miner observing a broadcast reveal transaction
  can discard the user's separately signed fee input and construct a standalone
  reveal transaction that spends the unencumbered `OP_CRYPTOCOMMIT` UTXO
  directly to fees (after satisfying any insertion burn). Wallets MUST
  therefore fund `OP_CRYPTOCOMMIT` outputs at the minimum relay dust threshold
  (and MUST NOT exceed a small wallet cap such as `1,000` satoshis), treating
  the entire UTXO value as forfeited at reveal time. Reveal transaction fees
  and any new insertion burn (`MIN_MIGRATION_INSERT_BURN`) MUST be funded by a
  separate signed input at index `k != i`.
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

1. Derive a confidential, single-purpose `staging_secp_pk` and 48-byte `secret`
   under the dedicated hardened namespace defined in `wallet/derivation.md`
   (coordinating with `m/20561'`).
2. Compute `target_pk_hash = SHA384(staging_secp_pk)` and anchor the 50-byte
   `OP_CRYPTOCOMMIT` output (`commit_height = H1`).
3. Keep `staging_secp_pk` strictly confidential until its onward commitment has
   confirmed and matured—do not publish it on-chain, export its parent `xpub`
   to watch-only wallets, reuse it as a receiving address, or disclose signing
   transcripts from which it can be recovered (`SC-6`).
4. Once a terminal PQ policy is active (either proactively or following a
   cryptographic breakthrough, even after standalone `secp256k1` spending is
   restricted):
   - Anchor hop 2 (`staging_secp_pk -> SHA384(pq_pk)`) at height `H2` targeting
     an active terminal PQ policy (valid because `OP_CRYPTOCOMMIT` is exempt
     under `SC-5` / `R18`), and allow it to mature (`COMMIT_MATURITY_TICKS =
     60000`). Hop 2 may be anchored before or alongside revealing hop 1.
   - Reveal hop 1 (`source_pk -> SHA384(staging_secp_pk)`), winning the
     priority ratchet against any post-breakthrough competing commitment
     (`H1 < H_adv_1`) while `staging_secp_pk` remains hidden behind SHA-384.
   - Reveal hop 2 (`staging_secp_pk -> SHA384(pq_pk)`) only after the hop-2
     commitment has confirmed and matured.
     **Anti-front-running invariant:** Hop 1 discloses only
     `SHA384(staging_secp_pk)`. Provided `staging_secp_pk` remains confidential
     until the hop-2 commitment has matured, any competing commitment
     constructed from information disclosed by the hop-2 reveal (including
     mempool observation prior to reveal confirmation) necessarily has strictly
     lower historical priority (`H_adv_2 > H2`), even if the competing
     commitment confirms before the honest hop-2 reveal. This property is
     subject to the stated reorganization and confidentiality assumptions.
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
   `wallet/hardware-signers.md` covering cryptographic validity, deterministic
   recovery, on-device authorization visibility, and untrusted-host assumptions
   (with explicit option to omit `0x02` if no template qualifies).
3. **Wallet derivation & recovery finalized:** `wallet/derivation.md` and
   `wallet/recovery.md` complete, covering both seed-recoverable and
   backup-recoverable profiles, staging-key confidentiality, and encrypted
   backup format.
4. **Normative test vectors published (`vectors/commitments.json`):**
   Covering at minimum:
   - Compressed (33B) and uncompressed (65B) `secp256k1` `source_pk`,
   - `CHIP-2026-06` compressed (66B) and uncompressed (98B) compound `source_pk`,
   - `sig_mode = 0x00` (Schnorr, low-S DER, high-S DER, and hybrid),
   - Distinct encodings of the same `secp256k1` curve point confirming distinct
     `source_pk_hash` identities,
   - `sig_mode = 0x00` edge cases (64-byte DER retry handling, high-S
     preservation),
   - `sig_mode = 0x01` (header parsing across `27..34`, compression-flag
     mismatch rejection, high-S, and rejected SegWit headers),
   - `sig_mode = 0x02` (if retained: exact unsigned `virtual_tx` serialization,
     `virtual_prev_tx`, BIP-143 sighash, `sigma`, and invalid version/sequence/
     output-order rejections),
   - Mainnet vs. non-mainnet (`BCH-TEST-*`) domain-separation vectors and
     cross-network rejection tests across all retained `sig_mode` values,
   - Negative cases (`target_pk_hash == SHA384(source_pk)`, invalid `sig_mode`,
     empty `sigma`, `0x01`/`0x02` paired with non-`secp256k1`, non-minimal
     `CompactSize`),
   - Duplicate digest `C` across multiple outputs/heights and priority ordering
     tie-breakers (`commit_height`, CTOR `commit_txid`, `commit_vout`), and
   - Staging-key mempool-disclosure ordering (`H2 < H_adv < H_rev2`).
   Every vector MUST publish intermediate values (`m`, `sig_payload`, `C`, and
   exact 50-byte `scriptPubKey`).
5. **Cross-wallet restoration demonstrated:** At least two independent wallet
   implementations pass end-to-end creation, indexed discovery, preimage
   reconstruction, and `target_pk` control tests for both recovery profiles.
6. **Directional ecosystem alignment:** Public alignment statements under
   `CHIP-2026-12_PQR` supporting future recognition of the finalized commitment
   standard in principle.
