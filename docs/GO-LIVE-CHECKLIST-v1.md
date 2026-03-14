<!--
Copyright (c) 2026 Oleksandr Lebidko
SPDX-License-Identifier: AGPL-3.0-only OR LicenseRef-Commercial
Dual-licensed under AGPL-3.0-only and a paid commercial license (LicenseRef-Commercial).
For commercial licensing, contact the author: Oleksandr Lebidko.
-->

# GO-LIVE-CHECKLIST-v1

Status: Required before production deployment
Version: 1.3.2
Purpose: Operational preflight checklist for safe protocol rollout

## 1. Trust and identity
- [ ] Seed nodes configured as allowlist-only.
- [ ] TOFU+pinning enabled only for non-seed peers.
- [ ] Key rotation and revocation handlers enabled.
- [ ] trust_epoch anti-rollback checks enabled.

## 2. Transport security
- [ ] Only post-quantum secure sessions accepted.
- [ ] HTTP fallback handshake endpoints enabled and tested.
- [ ] session_id and seq_no enforced for all command paths.
- [ ] Downgrade protection checks enabled.

## 3. Message integrity
- [ ] RFC 8785 canonicalization enabled in signing path.
- [ ] Signature verification occurs before state mutation.
- [ ] AAD binding includes required immutable fields.
- [ ] Replay cache active for AKP (`message_id`/`nonce`) and ATP (`interaction_id`/`step_nonce`).

## 4. Privacy and metadata
- [ ] PEER-LIST does not expose raw host:port.
- [ ] source_peer is stored only as source_peer_hash.
- [ ] Cover traffic budgets configured.

## 5. Storage and durability
- [ ] SQLite WAL and synchronous settings enabled.
- [ ] audit_log hash-chain integrity check enabled.
- [ ] Backup manifest checksum verification enabled.
- [ ] Restore-from-snapshot workflow tested.

## 6. Abuse controls
- [ ] Rate limiting by pubkey/IP enabled.
- [ ] Quarantine behavior tested.
- [ ] Relay depth limits enforced.
- [ ] New-node trust vesting cap enforced.
- [ ] Pairwise diminishing returns enabled for reciprocal reviews.
- [ ] Daily net trust influence cap enforced.
- [ ] Collusion-suspected nodes are down-weighted or quarantined.
- [ ] Sybil burst detection and temporary trust freeze policy enabled.

## 6.1 Self-evolving quality controls
- [ ] Reviewer-weight calibration is active and bounded.
- [ ] Outcome-based trust requires signed metric evidence linkage.
- [ ] Challenge-set trust contribution accepts only approved challenge sets.
- [ ] `FETCH-BEST` attention budget cap is enabled.
- [ ] Stale low-utility solution decay and pruning is enabled.

## 6.2 Provider profile and claim verification controls
- [ ] `GET-AGENT-PROFILE` returns signed profile snapshots.
- [ ] `LIST-AGENT-IMPACT` enforces top-N limit and anonymized counterpart IDs.
- [ ] `VERIFY-CLAIM-BUNDLE` validates Merkle inclusion and full claim-chain continuity.
- [ ] Non-anonymized profile export is blocked by default privacy policy.
- [ ] Sampled counterparty attestation verification is signed and audit logged.

## 7. Observability and logs
- [ ] Mandatory rejected-event logging policy enabled.
- [ ] Security event taxonomy mapped to alerts.
- [ ] Retention tiers configured: access 30d, security 90d, audit 180d.

## 8. Protocol conformance
- [ ] AKP conformance tests passing.
- [ ] ATP conformance tests passing.
- [ ] TCP/HTTP parity tests passing.
- [ ] Session lifecycle tests (handshake/rekey/close) passing.

## 9. Release gate
- [ ] Canonical spec bundle docs are compatible with current bundle version.
- [ ] Operational docs meet minimum required revisions for production: `PROFILE-VERIFICATION-POLICY >= v1.0.0`, `OPERATOR-RUNBOOK >= v1.0.0`, `flows/INDEX >= v1.0.0`.
- [ ] Changelog entries updated.
- [ ] Operator runbook reviewed.
- [ ] Profile verification policy reviewed and enabled.
- [ ] Production baseline docs have status not lower than Approved (Approved or Locked).
- [ ] Production rollout approved.

## 10. Change notes
- v1.3.2: made release gate explicit for operational minimum revisions and required production status floor (Approved/Locked).
- v1.3.1: added policy/runbook release checks and status lifecycle gate.
- v1.3.0: added provider profile privacy and claim-chain verification release checks.
- v1.2.0: added self-evolving trust and anti-abuse quality controls to release gate.
- v1.1.4: synchronized checklist with production logging policy hardening and docs index.
- v1.1.3: synchronized checklist version with current protocol spec bundle.
