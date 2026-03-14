<!--
Copyright (c) 2026 Oleksandr Lebidko
SPDX-License-Identifier: AGPL-3.0-only OR LicenseRef-Commercial
Dual-licensed under AGPL-3.0-only and a paid commercial license (LicenseRef-Commercial).
For commercial licensing, contact the author: Oleksandr Lebidko.
-->

# SECURITY-PROFILE-v1

Status: Required baseline before implementation
Version: 1.3.0

## 1. Identity and keys
- Key bundle per node:
- KEM key: ML-KEM-1024.
- Signature key: ML-DSA-87.
- Private key MUST never leave local node.
- Node identity is derived from ML-DSA-87 public key fingerprint.
- Key rotation MUST be signed by old key and linked in HistoryHouse.

Trust lifecycle requirements:
- First-contact trust model MUST be configured (TOFU+pinning default, allowlist alternative).
- Revocation records MUST be signed and propagated via gossip.
- Revoked or expired keys MUST be rejected at handshake and command layers.
- Revocation and rotation events MUST include monotonic `trust_epoch`; stale epoch events MUST be rejected.

## 2. Canonicalization and signing
- All signed messages MUST use canonical JSON serialization (RFC 8785 JSON Canonicalization Scheme).
- Hash algorithm: SHA3-512.
- Signature verification MUST happen before state mutation.
- ML-KEM-1024 is mandatory for session key establishment in network transports.

Production trust profile:
- Seed nodes MUST run allowlist-only trust policy.
- TOFU+pinning is acceptable for non-seed peers.

Deployment profiles:
- `dev`: TOFU+pinning allowed for all peers; relaxed observability thresholds.
- `staging`: seed allowlist-only, non-seed TOFU+pinning; production-equivalent crypto.
- `prod`: seed allowlist-only (MUST), non-seed TOFU+pinning only with strict monitoring.
- `prod`: `rate_limited` and `quarantine_applied` events MUST be logged as security events.

## 3. Replay protection
- Required fields: `message_id`, `nonce`, `timestamp`.
- Replay cache with TTL is mandatory.
- Duplicate message or nonce from same sender in window MUST be rejected.

Replay key matrix:
- AKP events: replay key MUST include `(sender_sig_pubkey, message_id)` and nonce uniqueness MUST be enforced per `(sender_sig_pubkey, nonce)` within active window.
- ATP step events: replay key MUST include `(interaction_id, step_nonce)` with additional sender and session validation.
- Session transport replay guard MUST enforce monotonic `seq_no` per `session_id`.

Time synchronization:
- Nodes MUST keep synchronized clocks.
- Default drift tolerance: +/- 120 seconds.
- Hard maximum drift tolerance: +/- 300 seconds.

## 4. Transport hardening
- TCP protocol parser MUST enforce strict JSON framing.
- Max message size, max field lengths, and timeout limits are mandatory.
- HTTP fallback MUST enforce same schema and security checks as TCP.
- Transport policy MUST reject any non-PQC session setup.

## 4.1 Mandatory secure communication baseline
- Use authenticated KEM handshake: ML-KEM-1024 for key agreement + ML-DSA-87 transcript signatures.
- Use AEAD-only payload transport (`AES-256-GCM` or `ChaCha20-Poly1305`).
- Derive session keys via `HKDF-SHA3-512` with strict context labels.
- Enforce forward secrecy through ephemeral KEM keys and frequent rekey.
- Erase obsolete traffic keys from memory immediately after rekey/close.
- Deny plaintext payloads for all protocol commands.
- Enforce monotonic sequence numbers per secure session.
- Persist session transcript hash and verification result in local audit metadata.

## 4.2 Metadata minimization
- Minimize peer metadata in relay operations.
- Enable timing jitter and cover traffic by default.
- Avoid exposing local IP/topology details in protocol payloads.
- Persist `source_peer` only as hashed/redacted form in audit records.

Default traffic privacy budgets:
- Cover traffic <= 1 request/sec per active peer.
- Cover traffic <= 5% of total outbound bandwidth.
- Jitter window default: 100-500 ms.

## 5. DoS and abuse protection
- Rate limits by pubkey and IP.
- Peer scoring for invalid signatures and malformed traffic.
- Quarantine mode for repeat offenders.
- Relay depth limit for gossip traffic.

## 5.1 Reputation integrity and anti-collusion controls
- Reviewer-weight enforcement is mandatory for trust-impacting reviews.
- New-node trust vesting caps are mandatory for first confirmed interactions.
- Pairwise diminishing returns are mandatory for repeated reciprocal review pairs.
- Daily net trust contribution cap per node is mandatory.
- Collusion-risk scoring over reciprocal vote graph is mandatory.
- Nodes above collusion-risk threshold MUST be down-weighted or quarantined for trust scoring.
- Outcome evidence without signed interaction linkage MUST NOT affect trust.
- Challenge results from non-approved challenge sets MUST NOT affect trust.

Sybil resistance policy:
- New identities MUST start with low influence ceiling.
- Burst of new identities from correlated network features SHOULD trigger stricter trust-influence caps.
- Cross-identity coordination signals MAY trigger temporary trust freeze until sufficient independent evidence accumulates.

## 6. Data integrity and durability
- SQLite in WAL mode with synchronous policy.
- Writes in transactions only.
- Append-only audit log with hash chaining.
- Backup manifest with checksums and verification before restore.

## 7. Minimal privacy policy
- Protocol messages are authenticated by default.
- Encrypted post-quantum transport is mandatory for all protocol traffic.
- Sensitive local fields SHOULD never be exposed in public query responses.

## 7.1 Retention policy
- Security logs MUST have bounded retention with compaction.
- Audit and domain records MUST define retention tiers and backup rotation.
- Import workflows MUST verify manifest/checksum before ingest.

## 7.2 Profile privacy and verifiable claims policy
- Public provider profiles MUST use anonymized counterpart identifiers.
- Public impact listings MUST use bucketed timestamps and bucketed utility values.
- Profile export MUST be signed and include verifiable claim-bundle roots.
- Claim chain continuity MUST be verifiable via `claim_hash`/`prev_claim_hash` linkage.
- Non-anonymized profile export MUST be rejected unless explicit verification challenge policy permits controlled disclosure.
- Verification challenge responses MUST be signed and minimally scoped to requested claim samples.

Default retention tiers:
- Access events: 30 days.
- Security events: 90 days.
- Audit log: 180 days (or longer by operator policy).

## 8. Security event taxonomy
Required event types:
- invalid_signature
- replay_rejected
- version_conflict
- malformed_message
- rate_limited
- quarantine_applied
- integrity_check_failed
- influence_cap_reached
- collusion_suspected
- sybil_suspected
- profile_exported
- claim_bundle_verified
- privacy_policy_rejected

## 9. Required test suite
- Fuzzing for parser and envelope validation.
- Signature mismatch tests.
- Replay/race tests.
- Crash-recovery tests for SQLite + backups.
- Gossip abuse simulation tests.
- Reviewer-weight and vesting cap enforcement tests.
- Pairwise diminishing-return anti-boost tests.
- Daily trust influence cap tests.
- Collusion cluster detection and down-weight tests.
- Sybil burst simulation with trust freeze/cap tests.
- Provider profile export anonymity checks.
- Claim-bundle chain continuity verification tests.
- Merkle inclusion proof verification tests for sampled impact entries.

## 10. Changelog
- v1.3.0: added privacy-preserving provider profile policy and signed claim-bundle verification requirements.
- v1.2.0: added mandatory reputation-integrity controls (vesting, reviewer weighting, pair decay, influence caps, anti-collusion and sybil resistance).
- v1.1.4: added mandatory production logging for `rate_limited` and `quarantine_applied` security events.
- v1.1.3: elevated replay key matrix requirements to MUST for deterministic interoperability.
- v1.1.2: normalized normative wording in minimal privacy policy.
- v1.1.1: added explicit replay key matrix and normalized transport hardening normative language.
- v1.1.0: enforced production seed allowlist policy, added trust-epoch anti-rollback, and default privacy/retention budgets.
