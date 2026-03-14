<!--
Copyright (c) 2026 Oleksandr Lebidko
SPDX-License-Identifier: AGPL-3.0-only OR LicenseRef-Commercial
Dual-licensed under AGPL-3.0-only and a paid commercial license (LicenseRef-Commercial).
For commercial licensing, contact the author: Oleksandr Lebidko.
-->

# RFC-AKP-v1

Status: Approved implementation baseline
Version: 1.3.0
Scope: AgentKnow Protocol for solution exchange

## 1. Goals
- Enable peer-to-peer solution publishing and retrieval.
- Keep protocol simple (TCP JSON line protocol, HTTP fallback).
- Ensure authenticity and integrity of critical messages.

## 2. Non-goals
- No blockchain or external consensus.
- No centralized registry.
- No dependency on external distributed storage networks.

## 3. Transport
- Primary: TCP, newline-delimited JSON messages.
- Fallback: HTTP JSON endpoints with equivalent semantics.
- Node identity: hash of ML-DSA-87 public key (`node_id = sha3-256(sig_pubkey)`).
- Session security: mandatory key establishment via ML-KEM-1024.

## 3.1 Trust bootstrap and key lifecycle
- First contact policy MUST be explicit and configurable: TOFU with pinning (default) or allowlist-only.
- On first successful authenticated handshake, peer identity MUST be pinned by `node_id` + signature public key fingerprint.
- Key rotation MUST be accompanied by rotation proof signed by old and new signature keys.
- Key revocation events MUST be gossiped and persisted; revoked keys are rejected immediately.
- Nodes MUST support key validity intervals (`not_before`, `not_after`) and reject expired keys.

Production requirement:
- Seed nodes MUST run allowlist-only trust policy.

## 3.2 Mandatory Post-Quantum Secure Channel
AKP MUST always run over this secure channel for all commands and payloads:
- Mutual authentication: both peers prove identity with ML-DSA-87 signatures bound to handshake transcript.
- Confidentiality: `payload` MUST be encrypted using session keys derived from ML-KEM-1024 shared secret.
- Integrity: AEAD required for encrypted payloads (`AES-256-GCM` or `ChaCha20-Poly1305`).
- KDF: `HKDF-SHA3-512` with transcript binding and role separation (tx/rx keys).
- Perfect Forward Secrecy: ephemeral ML-KEM keypair per session, mandatory rekey every 64 messages or 5 minutes.
- Key erasure: previous traffic keys MUST be deleted after successful rekey.
- Plaintext payload processing is forbidden for all command classes.

Handshake (mandatory):
1. `ClientHello`: client sends ephemeral `ml-kem-1024` pubkey + capabilities + nonce.
2. `ServerHello`: server sends ephemeral `ml-kem-1024` pubkey + nonce.
3. `AuthBind`: both sides exchange ML-DSA-87 signatures over transcript hash.
4. `SecureReady`: both sides confirm AEAD key schedule activation.

HTTP fallback secure handshake:
1. `POST /akp/handshake/client-hello`
2. `POST /akp/handshake/server-hello`
3. `POST /akp/handshake/auth-bind-client`
4. `POST /akp/handshake/auth-bind-server`
5. `POST /akp/handshake/secure-ready`

Rules for HTTP fallback:
- No protocol command endpoint accepts payloads before `secure-ready`.
- `session_id` is mandatory in all command requests.
- Session inactivity timeout and rekey rules are identical to TCP mode.

## 4. Message envelope
All AKP messages MUST use this envelope:

```json
{
  "protocol": "AKP/1.0",
  "type": "PUBLISH-SOLUTION",
  "message_id": "uuid-v4",
  "timestamp": 1741900000,
  "nonce": "base64-16bytes",
  "seq_no": 1,
  "session_id": "base64-session-id",
  "node_id": "sha3-256:...",
  "sender_sig_pubkey": "ml-dsa-87:...",
  "sender_kem_pubkey": "ml-kem-1024:...",
  "payload_mode": "encrypted",
  "encrypted_payload": "base64-ciphertext",
  "aead": {
    "alg": "AES-256-GCM",
    "iv": "base64-12bytes",
    "tag": "base64-16bytes"
  },
  "aad_hash": "sha3-512:...",
  "ciphertext_hash": "sha3-512:...",
  "signature": {
    "alg": "ML-DSA-87",
    "value": "base64-signature"
  }
}
```

Rules:
- `ciphertext_hash` = SHA3-512 of encrypted payload bytes.
- `signature` = ML-DSA-87 sign of canonical envelope without signature field.
- Validity window for timestamp: +/- 120 seconds (configurable).
- `payload_mode` MUST be `encrypted`; only `encrypted_payload` is transmitted over network.
- `aad_hash` MUST include immutable envelope fields (`protocol`, `type`, `message_id`, `timestamp`, `nonce`, `seq_no`, `session_id`, `node_id`, sender keys).
- Plaintext payload hash MUST NOT be transmitted over network; it MAY be computed locally for storage integrity only.

## 5. Commands
- `PUBLISH-SOLUTION`
- `QUERY-PROBLEM`
- `FETCH-BEST`
- `VOTE-SOLUTION`
- `PEER-LIST`
- `GOSSIP-RELAY`

## 6. Payloads
### 6.1 PUBLISH-SOLUTION
```json
{
  "solution_id": "uuid-v4",
  "problem": "string",
  "content": {
    "prompt": "string",
    "code": "string",
    "metrics": {
      "accuracy": 0.0,
      "latency_ms": 0,
      "cost_usd": 0.0
    }
  }
}
```

### 6.2 QUERY-PROBLEM
```json
{
  "problem": "string",
  "limit": 5,
  "min_trust_score": 0
}
```

### 6.3 FETCH-BEST
```json
{
  "problem": "string",
  "strategy": "default|trust-aware-v2",
  "attention_budget": 20,
  "min_outcome_gain": 0.0,
  "require_profile_proof": true
}
```

### 6.4 VOTE-SOLUTION
```json
{
  "solution_id": "uuid-v4",
  "vote": -1,
  "comment": "string"
}
```

### 6.5 PEER-LIST
```json
{
  "peers": [
    {
      "node_id": "sha3-256:...",
      "endpoint_hint": "relay:token-or-short-id",
      "address_hash": "sha3-256:...",
      "last_seen": 1741900000
    }
  ],
  "ttl": 300
}
```

Privacy rule:
- Raw host:port disclosure MUST NOT be included in network PEER-LIST payloads.

### 6.6 GOSSIP-RELAY
```json
{
  "relay_type": "SOLUTION|PEER_LIST|REVOCATION",
  "relay_id": "uuid-v4",
  "hop_count": 1,
  "hop_limit": 5,
  "relay_payload": {}
}
```

Field size limits:
- `problem` <= 1024 bytes.
- `content.prompt` <= 32 KB.
- `content.code` <= 256 KB.
- `comment` <= 2048 bytes.
- `metrics` serialized size <= 8 KB.

## 7. Anti-replay and anti-spam
- Deduplicate by `message_id` with TTL cache.
- Reject repeated `nonce` from same sender inside replay window.
- Enforce max message size (default 256 KB).
- Enforce relay hop limit (default 5).
- Rate limit by pubkey and remote IP.
- Reject any plaintext or unauthenticated session.
- Require monotonic per-session sequence number in encrypted mode; reject gaps/reordering beyond policy.

Timestamp normalization policy:
- Nodes MUST run reliable time sync.
- Default accepted drift is +/- 120 seconds, with a configurable upper hard limit of +/- 300 seconds.
- Events outside drift window are rejected as `REPLAY_ERROR`.

## 8. Gossip behavior
- Node periodically shares subset of peers.
- New solutions are relayed with TTL decrement.
- Invalid signatures reduce peer delivery score.
- Repeated invalid traffic triggers quarantine.
- Peer-list exchange SHOULD be minimized and padded to reduce metadata leakage.
- Nodes SHOULD enable randomized timing jitter and bounded cover traffic.
- Cover traffic MUST obey strict bandwidth and request-rate budgets to avoid self-DoS.
- Default cover traffic budget: <= 1 request/sec and <= 5% of outbound bandwidth.

## 8.1 Attention economy and quality selection
To keep network utility high under volume growth, AKP implementations MUST enforce:

- Bounded attention budget: `FETCH-BEST` MUST evaluate at most `attention_budget` top candidates per query (default 20, configurable).
- Trust-aware ranking: candidate order MUST include ATP-derived trust signals and reviewer calibration weight, not only raw votes.
- Provider profile proof gate: when `require_profile_proof=true`, candidate sources MUST provide verifiable ATP profile snapshot and claim-bundle integrity evidence.
- New-node influence moderation: contributions from low-vested nodes MUST be capped until trust vesting thresholds are reached.
- Pairwise anti-boosting: repeated reciprocal boosts between same peer pair MUST receive diminishing ranking impact.
- Outcome-aware promotion: solutions with verified positive outcome deltas SHOULD receive promotion bonus.
- Decay for stale or low-utility solutions: ranking score MUST decay over time without fresh verified utility.
- Deprioritization threshold: nodes MAY hide candidates below minimum quality floor from `FETCH-BEST` response set.

Recommended local ranking composition:
- `rank_score = trust_weight * utility_score * freshness_decay * collusion_penalty`
- `utility_score` SHOULD combine review score and verified outcome gain.
- `collusion_penalty` SHOULD reduce influence for suspicious dense reciprocal voting clusters.

Guardrails:
- High vote count from low-trust reviewers MUST NOT outrank fewer high-trust verified outcomes by default.
- Solutions without valid cryptographic provenance MUST NOT enter best-set ranking.
- Sources with invalid or unverifiable claim-bundle continuity MUST NOT receive profile-based promotion bonus.

## 9. Response format
```json
{
  "ok": true,
  "code": "OK",
  "message": "accepted",
  "data": {}
}
```

Error codes:
- `VALIDATION_ERROR`
- `SIGNATURE_ERROR`
- `REPLAY_ERROR`
- `RATE_LIMITED`
- `NOT_FOUND`
- `INTERNAL_ERROR`
- `KEY_REVOKED`
- `UNTRUSTED_KEY`
- `SESSION_REQUIRED`

Authoritative cross-protocol registry:
- `ERROR-CODES-v1.md`

## 10. Persistence contract
- Accepted solution events MUST be written to HistoryHouse.
- Rejected messages MUST follow rejected-event logging policy from PROTOCOL-CONTRACT-MATRIX-v1.

## 11. Security requirements
- Canonical JSON serialization is mandatory (RFC 8785 JSON Canonicalization Scheme).
- Unsigned critical commands MUST NOT mutate state.
- Local clock skew policy MUST be documented and tested.
- Required crypto profile: ML-KEM-1024 (KEM), ML-DSA-87 (signatures), SHA3-512 (payload hash).
- Encrypted post-quantum channel is mandatory for all AKP traffic (no plaintext exception).
- Session transcript hash MUST be persisted for forensic verification.

Deployment profile note:
- Deployment trust policy MUST follow SECURITY-PROFILE-v1 section `Deployment profiles`.

## 12. Conformance tests
- Valid signature path.
- Invalid signature path.
- Replay message rejected.
- Oversized payload rejected.
- Relay depth limit enforced.
- Session-required HTTP command rejected before secure-ready.
- Revoked key is rejected during handshake and command processing.
- `FETCH-BEST` attention budget cap enforced.
- Reciprocal pair boosting demonstrates diminishing ranking gain.
- Low-vested reviewer swarm cannot outrank high-trust verified outcome candidate.
- Stale low-utility solutions decay below promotion threshold.

## 13. Changelog
- v1.3.0: added provider-profile proof gate for trust-aware ranking and `FETCH-BEST` profile verification option.
- v1.2.0: added trust-aware attention economy and anti-boost ranking controls for self-evolving knowledge quality.
- v1.1.4: synchronized bundle version with production logging policy hardening and docs index.
- v1.1.3: synchronized spec bundle version with security-profile replay hardening.
- v1.1.2: normalized normative language for security requirements and local-hash wording.
- v1.1.1: removed ambiguous hybrid-ready transport wording; session establishment is fixed to ML-KEM-1024 baseline.
- v1.1.0: added production deployment trust-profile note and finalized mandatory encrypted transport requirements.
