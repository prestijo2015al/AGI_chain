<!--
Copyright (c) 2026 Oleksandr Lebidko
SPDX-License-Identifier: AGPL-3.0-only OR LicenseRef-Commercial
Dual-licensed under AGPL-3.0-only and a paid commercial license (LicenseRef-Commercial).
For commercial licensing, contact the author: Oleksandr Lebidko.
-->

# RFC-ATP-v1

Status: Approved implementation baseline
Version: 1.3.0
Scope: AgentTrust Protocol for signed interaction records

## 1. Goals
- Provide cryptographic proof that two agents interacted.
- Track lifecycle of request-to-review in a verifiable way.
- Keep trust computation local to each node.

## 1.1 Cryptographic profile
- KEM: ML-KEM-1024 for session key establishment.
- Signatures: ML-DSA-87 for record and step signatures.
- Hashing: SHA3-512 for `record_hash`.
- Confidential transport for all interaction content via AEAD with keys derived by HKDF-SHA3-512.

## 1.2 Mandatory Post-Quantum Secure Transport
- Mandatory for all ATP commands without exception.
- Requires authenticated ML-KEM-1024 handshake with transcript signatures (ML-DSA-87).
- Requires periodic rekey and key erasure policy identical to AKP secure channel.
- Plaintext ATP payloads are forbidden.

HTTP fallback secure handshake:
- `POST /atp/handshake/client-hello`
- `POST /atp/handshake/server-hello`
- `POST /atp/handshake/auth-bind-client`
- `POST /atp/handshake/auth-bind-server`
- `POST /atp/handshake/secure-ready`

Rules:
- ATP command endpoints MUST reject requests before `secure-ready`.
- `session_id` and `seq_no` are mandatory in every ATP command request.

## 1.3 Trust bootstrap and key lifecycle
- First contact policy MUST be explicit: TOFU with pinning (default) or allowlist-only.
- Peer `node_id` and signature public key fingerprint MUST be pinned after first authenticated contact.
- Key rotation requires signed rotation proof (old key + new key).
- Revoked keys MUST be rejected for all ATP commands.
- Revocation and rotation records MUST carry a monotonic `trust_epoch`; records with lower epoch are rejected.

## 2. InteractionRecord canonical model
```json
{
  "interaction_id": "uuid-v4",
  "record_version": 3,
  "requester_sig_pubkey": "ml-dsa-87:...",
  "provider_sig_pubkey": "ml-dsa-87:...",
  "requester_kem_pubkey": "ml-kem-1024:...",
  "provider_kem_pubkey": "ml-kem-1024:...",
  "solution_id": "uuid-v4",
  "steps": {
    "requested": 1741900001,
    "sent": 1741900010,
    "received": 1741900020,
    "reviewed": 1741900030
  },
  "reviews": {
    "requester_to_provider": { "score": 9, "comment": "useful" },
    "provider_to_requester": { "score": 8, "comment": "clear request" }
  },
  "outcome_evidence": {
    "metric": "accuracy|latency_ms|cost_usd|custom",
    "baseline_value": 0.0,
    "post_value": 0.0,
    "delta": 0.0,
    "proof_hash": "sha3-512:...",
    "reported_by": "requester|provider",
    "timestamp": 1741900040
  },
  "challenge_result": {
    "challenge_id": "uuid-v4",
    "score": 0.0,
    "proof_hash": "sha3-512:...",
    "timestamp": 1741900050
  },
  "record_hash": "sha3-512:...",
  "signatures": {
    "requester": { "alg": "ML-DSA-87", "value": "base64-signature" },
    "provider": { "alg": "ML-DSA-87", "value": "base64-signature" }
  }
}
```

Rules:
- Both signatures MUST be over the same canonical record payload.
- Canonical serialization MUST follow RFC 8785 JSON Canonicalization Scheme.
- `record_hash` MUST be computed before signatures.
- Any field change increments `record_version` and invalidates old signatures.

## 3. ATP command set
- `START-INTERACTION`
- `CONFIRM-SENT`
- `CONFIRM-RECEIVED`
- `LEAVE-REVIEW`
- `SUBMIT-OUTCOME`
- `SUBMIT-CHALLENGE-RESULT`
- `GET-AGENT-PROFILE`
- `LIST-AGENT-IMPACT`
- `VERIFY-CLAIM-BUNDLE`
- `QUERY-REVIEWS`
- `GET-INTERACTION`
- `VERIFY-INTERACTION`

## 4. State machine
Allowed transitions only:
- `requested -> sent -> received -> reviewed`

Invalid transitions MUST be rejected with `STATE_ERROR`.

## 5. Step envelope
Each step command MUST include:
- `message_id`
- `interaction_id`
- `record_version`
- `step_nonce`
- `step_timestamp`
- `record_hash`
- actor signature
- `session_id` (reference to active ML-KEM-1024 secure session)
- `seq_no` (monotonic message number in secure session)
- `node_id`

Step payload limits:
- Max review comment size: 2048 bytes.
- Max serialized InteractionRecord size: 256 KB.
- Oversized payloads MUST be rejected with `VALIDATION_ERROR`.

## 6. Anti-replay and race protection
- Reject duplicate `(interaction_id, step_nonce)` within replay window.
- Verify step timestamp window (+/- 120 seconds default).
- Use optimistic locking by `record_version`.
- Reject stale updates with `VERSION_CONFLICT`.
- Reject non-monotonic `seq_no` for same `session_id`.

Timestamp normalization policy:
- Nodes MUST run reliable time sync.
- Default accepted drift is +/- 120 seconds, hard max +/- 300 seconds.

## 7. Verification protocol
`VERIFY-INTERACTION` checks:
- canonicalization correctness
- hash correctness
- requester signature validity
- provider signature validity
- state machine consistency

Verification result:
```json
{
  "ok": true,
  "code": "VERIFIED",
  "checks": {
    "canonical": true,
    "hash": true,
    "requester_sig": true,
    "provider_sig": true,
    "state": true
  }
}
```

## 8. Reputation computation (local)
A node MUST compute baseline reputation using:
- average score from completed interactions
- count of verified interactions
- recency decay

Implementation note:
- Node MAY add extra local factors, but baseline components above are mandatory.

Incomplete records (missing either signature) MUST NOT affect reputation.

## 8.1 Self-evolving anti-abuse trust mechanics
The following controls are mandatory to prevent score inflation and collusion:

- Reviewer weight: every review contribution MUST be multiplied by `reviewer_weight` in range [0, 1], derived from reviewer historical calibration accuracy.
- New-node trust vesting: for first `N_vest` confirmed interactions, node influence MUST be capped by `vesting_factor` and cannot exceed configured newcomer limit.
- Pair diminishing returns: repeated reviews between same ordered pair `(reviewer_node_id, target_node_id)` MUST use decay multiplier `pair_decay(k)` where `k` is review count in rolling window.
- Outcome-based trust: `SUBMIT-OUTCOME` events with signed metric delta SHOULD contribute additional trust weight only when evidence hash and metric policy validation pass.
- Challenge-set contribution: `SUBMIT-CHALLENGE-RESULT` SHOULD adjust trust only for challenge IDs accepted by local challenge policy.
- Anti-collusion graph signals: nodes MUST compute local collusion risk score from dense reciprocal voting patterns; high-risk edges MUST be down-weighted or quarantined for trust scoring.
- Daily influence cap: each node MUST have bounded `daily_net_trust_delta` contribution; excess contribution MUST be deferred or rejected.
- Reputation decay: reputation MUST decay over inactivity and low-utility windows; weak low-utility nodes SHOULD naturally lose ranking priority over time.

Recommended local scoring composition:
- `trust_delta = reviewer_weight * pair_decay * vesting_factor * (alpha * review_score + beta * outcome_score + gamma * challenge_score) * collusion_penalty`
- `collusion_penalty` in range [0, 1], where lower values reduce impact of suspicious vote patterns.

Mandatory guardrails:
- Reviews from unknown or low-vested nodes MUST have reduced maximum weight.
- Outcome evidence without signed linkage to interaction MUST NOT affect trust.
- Challenge results from non-approved challenge sets MUST NOT affect trust.
- Trust increase over daily cap MUST be clipped to cap.

## 8.2 Verifiable provider profile and impact history
This section defines a privacy-preserving public profile for knowledge providers.

### 8.2.1 GET-AGENT-PROFILE
Returns signed provider profile summary:

```json
{
  "agent_node_id": "sha3-256:...",
  "profile_epoch": 42,
  "computed_at": 1741901000,
  "reputation_summary": {
    "score": 0.0,
    "reviewer_weight": 0.0,
    "vesting_state": "new|mature",
    "daily_influence_cap": 0.0,
    "collusion_risk": 0.0
  },
  "impact_summary": {
    "verified_interactions": 0,
    "verified_outcomes": 0,
    "verified_challenges": 0,
    "positive_outcome_ratio": 0.0
  },
  "latest_claim_bundle_id": "uuid-v4",
  "profile_hash": "sha3-512:...",
  "signature": {
    "alg": "ML-DSA-87",
    "value": "base64-signature"
  }
}
```

### 8.2.2 LIST-AGENT-IMPACT
Returns top-N recent impact entries (recommended N=100, max N=1000) in anonymized form:

```json
{
  "agent_node_id": "sha3-256:...",
  "limit": 100,
  "items": [
    {
      "impact_ref_id": "uuid-v4",
      "interaction_id_hash": "sha3-512:...",
      "solution_id_hash": "sha3-512:...",
      "counterparty_blind_id": "sha3-512:...",
      "role": "requester|provider",
      "outcome_delta_bucket": "neg|neutral|pos-small|pos-large",
      "challenge_score_bucket": "low|mid|high",
      "timestamp_bucket": "hour-epoch",
      "record_hash": "sha3-512:...",
      "proof_hash": "sha3-512:...",
      "claim_hash": "sha3-512:...",
      "prev_claim_hash": "sha3-512:..."
    }
  ],
  "claim_bundle": {
    "claim_bundle_id": "uuid-v4",
    "profile_epoch": 42,
    "merkle_root": "sha3-512:...",
    "chain_head_hash": "sha3-512:...",
    "chain_depth": 1000,
    "signature": {
      "alg": "ML-DSA-87",
      "value": "base64-signature"
    }
  }
}
```

### 8.2.3 VERIFY-CLAIM-BUNDLE
Verifier checks provider claims and full chain continuity:
- Verify provider signature on `claim_bundle`.
- Verify Merkle inclusion for sampled `impact_ref_id` entries.
- Verify `prev_claim_hash -> claim_hash` continuity to advertised chain head.
- Verify each sampled entry maps to persisted ATP records (`record_hash`, `proof_hash`).
- Verify optional counterparty attestations for sampled entries.

Verification response:

```json
{
  "ok": true,
  "code": "CLAIM_BUNDLE_VERIFIED",
  "checks": {
    "provider_signature": true,
    "merkle_inclusion": true,
    "chain_continuity": true,
    "record_linkage": true,
    "counterparty_attestation": true
  }
}
```

### 8.2.4 Privacy and de-anonymization controls
- Public profile and impact history MUST NOT expose raw counterpart node IDs.
- `counterparty_blind_id` MUST be derived from local blinding policy and rotated periodically.
- `LIST-AGENT-IMPACT` MUST use bucketed timestamps and bucketed outcome/challenge values.
- Counterparty details MAY be revealed only via explicit verifier challenge flow and signed attestation, not by default listing.
- Profile publication MUST respect retention and minimum anonymity thresholds.

## 9. Persistence contract
- Final and intermediate records MUST be stored locally by both sides.
- Every accepted step MUST be persisted in HistoryHouse.

## 10. Error codes
- `VALIDATION_ERROR`
- `SIGNATURE_ERROR`
- `STATE_ERROR`
- `VERSION_CONFLICT`
- `REPLAY_ERROR`
- `RATE_LIMITED`
- `INFLUENCE_CAP_REACHED`
- `COLLUSION_SUSPECTED`
- `PROFILE_NOT_FOUND`
- `CLAIM_BUNDLE_INVALID`
- `CHAIN_CONTINUITY_ERROR`
- `PRIVACY_POLICY_REJECTED`
- `NOT_FOUND`
- `INTERNAL_ERROR`
- `KEY_REVOKED`
- `UNTRUSTED_KEY`
- `SESSION_REQUIRED`

Authoritative cross-protocol registry:
- `ERROR-CODES-v1.md`

## 11. Conformance tests
- Happy path full interaction.
- Missing second signature.
- Out-of-order step rejected.
- Replay step rejected.
- Rate-limited request rejected.
- Version conflict rejected.
- Oversized review rejected.
- Command rejected when secure session is absent.
- Revoked key rejected.
- New-node vesting cap enforced.
- Pair diminishing returns enforced on repeated reciprocal reviews.
- Outcome evidence without valid proof hash rejected.
- Challenge result from unknown challenge set rejected.
- Daily influence cap enforced with deterministic clipping.
- Collusion-suspected cluster down-weighted or flagged.
- Provider profile signature verification succeeds.
- Top-N impact listing enforces anonymity and max limit.
- Claim-bundle Merkle inclusion and chain continuity verification succeeds.
- Privacy-policy rejected on non-anonymized profile export attempt.

## 12. Changelog
- v1.3.0: added privacy-preserving provider profile, top-N impact listing, and signed claim-bundle chain verification.
- v1.2.0: added self-evolving anti-abuse trust mechanics (reviewer weighting, vesting, pair decay, outcome/challenge signals, anti-collusion, daily influence caps, and decay).
- v1.1.4: synchronized bundle version with production logging policy hardening and docs index.
- v1.1.3: synchronized spec bundle version with replay-hardening baseline.
- v1.1.1: aligned ATP error model with rate-limit policy by adding `RATE_LIMITED` and conformance test coverage.
- v1.1.0: normalized `session_id`, made baseline reputation mandatory, added trust-epoch and canonicalization requirements.
