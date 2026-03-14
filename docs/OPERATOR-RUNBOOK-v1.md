<!--
Copyright (c) 2026 Oleksandr Lebidko
SPDX-License-Identifier: AGPL-3.0-only OR LicenseRef-Commercial
Dual-licensed under AGPL-3.0-only and a paid commercial license (LicenseRef-Commercial).
For commercial licensing, contact the author: Oleksandr Lebidko.
-->

# OPERATOR-RUNBOOK-v1

Status: Required before production rollout
Version: 1.0.1
Purpose: Incident and operations runbook for trust profile verification and anti-abuse controls

## 1. Scope
This runbook covers:
- claim-bundle verification failures
- privacy policy rejections
- collusion and sybil response
- trust freeze/unfreeze operations
- recovery and audit procedures

## 2. Severity levels
- `SEV-1`: chain continuity break in trusted provider profile.
- `SEV-2`: repeated claim verification hard-fail for a high-impact provider.
- `SEV-3`: privacy policy rejected export attempts.
- `SEV-4`: transient soft-fail due to network instability.

## 3. Incident playbooks
### 3.1 Claim chain continuity failure
1. Mark provider profile as untrusted for ranking boost.
2. Emit `claim_chain_continuity_failed` event.
3. Trigger high-risk re-verification policy.
4. Request signed challenge attestation from sampled counterparties.
5. If mismatch persists, quarantine provider trust influence.

### 3.2 Privacy policy rejection storm
1. Confirm rejected payloads include non-anonymized fields.
2. Block export path for offending node/session.
3. Emit `privacy_policy_rejected` and `rate_limited` events.
4. Require operator approval for any temporary disclosure override.

### 3.3 Collusion/sybil escalation
1. Raise risk tier to high-risk verification.
2. Apply trust influence cap and freeze if threshold crossed.
3. Reduce ranking impact via collusion penalty.
4. Re-evaluate after evidence window and challenge verification.

## 4. Trust freeze controls
- `freeze_on`: hard-fail cryptographic mismatch, chain break, severe collusion evidence.
- `freeze_off`: verified recovery with consecutive successful checks.
- All freeze toggles MUST be audit logged with operator identity.

## 5. Recovery checklist
- Verify hash-chain integrity in HistoryHouse.
- Validate latest snapshot and manifest checksums.
- Replay verification logs to rebuild trust decision context.
- Re-enable provider influence only after pass status.

## 6. Operator commands (logical)
- `trust.freezeProvider(node_id, reason)`
- `trust.unfreezeProvider(node_id, evidence_ref)`
- `trust.forceVerifyProfile(node_id, tier)`
- `history.exportVerificationAudit(node_id, range)`

## 7. Post-incident review
- Record timeline and root cause.
- Update risk thresholds or sampling tier policy.
- Add regression tests for discovered failure mode.
- Document lessons in changelog.

## 8. Repository policy enforcement checks
- Confirm branch protection requires successful status checks before merge.
- Confirm `CLA Gate` is configured as a required check.
- Confirm `cla:override` usage is restricted to maintainers and documented in PR discussion.

## 9. Changelog
- v1.0.1: added repository policy enforcement checks for CLA gate and branch protection.
- v1.0.0: initial operational runbook for profile verification, privacy controls, and trust incident response.
