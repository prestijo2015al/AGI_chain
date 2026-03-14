<!--
Copyright (c) 2026 Oleksandr Lebidko
SPDX-License-Identifier: AGPL-3.0-only OR LicenseRef-Commercial
Dual-licensed under AGPL-3.0-only and a paid commercial license (LicenseRef-Commercial).
For commercial licensing, contact the author: Oleksandr Lebidko.
-->

# PROFILE-VERIFICATION-POLICY-v1

Status: Required for production profile trust
Version: 1.0.0
Purpose: Define deterministic verification sampling policy for provider profile claims

## 1. Goals
- Make provider profile verification predictable and auditable.
- Balance verification cost and fraud detection probability.
- Enforce privacy-preserving verification by default.

## 2. Verification tiers
Use risk-tiered sampling by default:

- `low-risk`: verify `k=5` random claims from top-N bundle.
- `medium-risk`: verify `k=20` claims plus 2 counterparty attestations.
- `high-risk`: verify `k=100` claims plus 10 counterparty attestations and full chain continuity segment.
- `critical`: verify full bundle integrity and mandatory challenge attestations.

Risk tier inputs:
- collusion risk score
- sybil risk score
- newcomer vesting state
- prior verification failure rate

## 3. Deterministic sampling rules
- Sampling seed MUST be derived from `claim_bundle_id + verifier_node_id + time_bucket`.
- Same input parameters MUST produce identical sampled claim list.
- Sampling output MUST be persisted for audit reproducibility.

## 4. Chain verification depth
- Minimum checks:
  - provider signature over claim bundle
  - merkle inclusion for sampled claims
  - claim hash continuity from sampled claims to declared chain head
- Additional checks by tier:
  - medium+: verify at least one continuity window of 100 claims
  - high+: verify continuity windows totaling at least 500 claims
  - critical: verify complete continuity for exported range

## 5. Time and retry budgets
- `verify_timeout_ms` default: 5000 per remote request.
- `max_retries` default: 2 with exponential backoff.
- Verification session hard cap: 120 seconds unless operator override.

## 6. Decision policy
- `pass`: all required checks succeed.
- `soft_fail`: transient network errors exceed retry budget; keep previous trust state and retry later.
- `hard_fail`: cryptographic mismatch, continuity break, or policy violation.

Trust handling:
- `pass` -> apply profile trust weight as configured.
- `soft_fail` -> no trust increase.
- `hard_fail` -> apply penalty and emit security events.

## 7. Privacy constraints
- Public verification path MUST use anonymized counterpart IDs.
- Counterparty reveal MUST be challenge-scoped and signed.
- Verifier MUST request minimal disclosure for each challenge.

## 8. Required events
- `profile_verification_started`
- `profile_verification_soft_fail`
- `profile_verification_hard_fail`
- `claim_chain_continuity_failed`
- `counterparty_attestation_mismatch`

## 9. Required tests
- Deterministic sampling reproducibility test.
- Tier escalation test from low-risk to high-risk.
- Continuity break detection test.
- Merkle inclusion failure test.
- Privacy challenge minimal-disclosure test.

## 10. Changelog
- v1.0.0: initial deterministic profile verification policy with tiered sampling and cost controls.
