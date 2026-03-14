<!--
Copyright (c) 2026 Oleksandr Lebidko
SPDX-License-Identifier: AGPL-3.0-only OR LicenseRef-Commercial
Dual-licensed under AGPL-3.0-only and a paid commercial license (LicenseRef-Commercial).
For commercial licensing, contact the author: Oleksandr Lebidko.
-->

# PROTOCOL-CONTRACT-MATRIX-v1

Status: Approved implementation baseline
Version: 1.3.0
Purpose: Bind AKP/ATP protocol events to HistoryHouse persistence rules

## 1. AKP to HistoryHouse
- `PUBLISH-SOLUTION` accepted -> persist solution record + provenance + audit event.
- `VOTE-SOLUTION` accepted -> persist vote event + recalculated local score.
- `QUERY-PROBLEM` and `FETCH-BEST` -> persist access event logging.

## 2. ATP to HistoryHouse
- `START-INTERACTION` accepted -> persist interaction state requested.
- `CONFIRM-SENT` accepted -> persist state sent with provider signature.
- `CONFIRM-RECEIVED` accepted -> persist state received with requester signature.
- `LEAVE-REVIEW` accepted -> persist reviews and move to reviewed if valid.
- `SUBMIT-OUTCOME` accepted -> persist outcome evidence and computed outcome delta.
- `SUBMIT-CHALLENGE-RESULT` accepted -> persist challenge score evidence and validation result.
- `VERIFY-INTERACTION` -> persist verification result as audit event.
- `REPUTATION-UPDATE` local -> persist trust delta, capped delta, and reasons.
- `GET-AGENT-PROFILE` local -> persist signed profile snapshot metadata.
- `LIST-AGENT-IMPACT` local -> persist claim-bundle metadata and export audit event.
- `VERIFY-CLAIM-BUNDLE` local -> persist verification report and sampled attestation outcomes.

## 2.1 Trust lifecycle to HistoryHouse
- `KEY-ROTATION` accepted -> persist trust event with `trust_epoch`, old/new key fingerprints, and verification result.
- `KEY-REVOCATION` accepted -> persist trust event with `trust_epoch`, revoked key fingerprints, reason, and verification result.
- Replayed or stale trust events MUST be rejected and logged as security events.

## 3. Mandatory persisted fields
- protocol
- command
- message_id
- node_id
- sender_sig_pubkey
- sender_kem_pubkey
- timestamp
- session_id
- seq_no
- trust_epoch (when present for rotation/revocation events)
- ciphertext_hash or record_hash
- verification_result
- source_peer_hash
- reviewer_weight (when command is `LEAVE-REVIEW`)
- vesting_factor (when trust delta is computed)
- pair_decay_factor (when trust delta is computed)
- collusion_penalty (when trust delta is computed)
- daily_trust_delta (for trust update events)
- trust_delta_capped (for trust update events)
- profile_epoch (for profile snapshot and claim bundles)
- claim_bundle_id (for profile export and verification)
- claim_hash and prev_claim_hash (for chain continuity)
- merkle_root and chain_head_hash (for claim bundle integrity)
- counterparty_blind_id (for anonymized impact listing)

## 4. Idempotency keys
- AKP: `message_id`
- ATP steps: `(interaction_id, record_version, step_nonce)`
- ATP outcome events: `(interaction_id, message_id, proof_hash)`
- ATP challenge events: `(challenge_id, message_id, proof_hash)`
- ATP claim entries: `(claim_bundle_id, claim_hash)`
- ATP profile snapshots: `(agent_node_id, profile_epoch, profile_hash)`
- Trust lifecycle events: `(node_id, trust_epoch, message_id)`

## 5. Reject rules
Any event MUST be rejected if:
- signature invalid
- replay detected
- stale trust_epoch
- state transition invalid
- schema invalid
- influence cap exceeded without clipping policy
- challenge set not approved by local policy
- claim chain continuity broken
- anonymization threshold not met for profile export

Rejected events MUST follow section 5.1 rejected-event logging policy and MUST NOT be saved in domain tables.

## 5.1 Rejected event logging policy
- `signature invalid` -> MUST log security event.
- `replay detected` -> MUST log security event.
- `stale trust_epoch` -> MUST log security event.
- `state transition invalid` -> SHOULD log security event.
- `schema invalid` -> SHOULD log security event.
- `rate_limited` -> SHOULD log security event (MUST in `prod` profile).

## 6. Recovery rules
- On startup, run integrity check for audit hash-chain.
- On mismatch, mark DB degraded and load last valid snapshot.
- Never auto-accept unverified imported records.

## 7. Changelog
- v1.3.0: added profile snapshot and claim-bundle persistence contracts with chain continuity and anonymization constraints.
- v1.2.0: added outcome/challenge/reputation persistence contracts and mandatory trust-integrity fields.
- v1.1.4: strengthened `rate_limited` logging guidance to SHOULD with production MUST override.
- v1.1.3: synchronized spec bundle version with replay-hardening baseline.
- v1.1.1: added `stale trust_epoch` to mandatory reject rules for consistency with logging policy.
- v1.1.0: added trust lifecycle persistence section, normalized session fields, and explicit rejected-event logging policy.
