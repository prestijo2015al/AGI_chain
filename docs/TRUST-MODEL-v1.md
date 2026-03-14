<!--
Copyright (c) 2026 Oleksandr Lebidko
SPDX-License-Identifier: AGPL-3.0-only OR LicenseRef-Commercial
Dual-licensed under AGPL-3.0-only and a paid commercial license (LicenseRef-Commercial).
For commercial licensing, contact the author: Oleksandr Lebidko.
-->

# TRUST-MODEL-v1

Status: Required before implementation
Version: 1.3.0
Purpose: Define first-contact trust, key pinning, rotation, and revocation lifecycle

## 1. First-contact policy
- Default policy: TOFU + pinning.
- Alternative policy: allowlist-only.
- On first authenticated session, node pins:
  - node_id
  - signature public key fingerprint
  - kem public key fingerprint

Production recommendation:
- Seed nodes MUST use allowlist-only.
- TOFU + pinning MUST be limited to non-seed peer discovery.

## 2. Pinned identity checks
- Any mismatch of pinned identity fields MUST fail with `UNTRUSTED_KEY`.
- Rotation proof is required to accept changed keys.

## 3. Key rotation
Rotation record format:
```json
{
  "type": "KEY-ROTATION",
  "message_id": "uuid-v4",
  "node_id": "sha3-256:...",
  "trust_epoch": 12,
  "old_sig_pubkey": "ml-dsa-87:...",
  "new_sig_pubkey": "ml-dsa-87:...",
  "old_kem_pubkey": "ml-kem-1024:...",
  "new_kem_pubkey": "ml-kem-1024:...",
  "timestamp": 1741900000,
  "sig_old": "...",
  "sig_new": "..."
}
```

Rules:
- Both signatures are mandatory.
- Rotation acceptance requires monotonic timestamp and replay checks.
- `trust_epoch` MUST strictly increase for accepted rotation records.
- Rotation records with `trust_epoch` <= current known epoch MUST be rejected.
- `message_id` MUST be unique and validated via replay cache.

## 4. Key revocation
Revocation record format:
```json
{
  "type": "KEY-REVOCATION",
  "message_id": "uuid-v4",
  "node_id": "sha3-256:...",
  "trust_epoch": 13,
  "revoked_sig_pubkey": "ml-dsa-87:...",
  "revoked_kem_pubkey": "ml-kem-1024:...",
  "reason": "compromise|retire|unknown",
  "timestamp": 1741900000,
  "signature": "..."
}
```

Rules:
- Revocation MUST be signed by latest valid signature key.
- If signing key is compromised, emergency allowlist override is used.
- Revocation events MUST be gossiped and persisted.
- `trust_epoch` MUST strictly increase; stale revocation events are rejected.
- Revocation records with `trust_epoch` <= current known epoch MUST be rejected.
- `message_id` MUST be unique and validated via replay cache.

## 5. Key validity
- Every key pair has `not_before` and `not_after`.
- Expired keys MUST be rejected.
- A grace window MAY be configured only for receive-side validation logs, not acceptance.

## 6. Recovery policy
- On trust mismatch, node enters quarantine for peer.
- Peer can be re-trusted only by operator approval or valid rotation proof.

## 6.1 Trust vesting and influence bounds
- New node influence MUST start below configured vesting ceiling.
- Vesting factor MUST increase only with confirmed interactions and valid outcomes.
- Reciprocal review loops between same peer pair MUST apply diminishing returns.
- Daily trust contribution per node MUST be capped.
- Nodes flagged as collusion-suspected SHOULD be down-weighted until confidence recovers.
- Nodes flagged as sybil-suspected MAY be trust-frozen until independent evidence threshold is met.

## 6.2 Provider profile trust policy
- Provider profile snapshots MUST be signed by provider identity key.
- Profile-based trust boost MUST require valid claim-bundle signature and chain continuity.
- Profile impact entries MUST use anonymized counterpart identifiers in public export.
- Counterparty identity reveal for verification MUST be challenge-scoped and minimal.
- Unverifiable profile claims MUST NOT increase trust score.

## 7. Required tests
- TOFU pinning success path.
- Mismatch rejection path.
- Valid rotation path.
- Revocation propagation path.
- Expired key rejection path.

## 8. Changelog
- v1.3.0: added provider profile trust policy for signed anonymized claims and chain continuity checks.
- v1.2.0: added explicit trust vesting, influence caps, and collusion/sybil handling rules.
- v1.1.4: synchronized bundle version with production logging policy hardening and docs index.
- v1.1.3: synchronized spec bundle version with replay-hardening baseline.
- v1.1.1: normalized normative wording for key-validity grace window.
- v1.1.0: added mandatory `message_id` for key-rotation and key-revocation events.
