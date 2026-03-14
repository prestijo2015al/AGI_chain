<!--
Copyright (c) 2026 Oleksandr Lebidko
SPDX-License-Identifier: AGPL-3.0-only OR LicenseRef-Commercial
Dual-licensed under AGPL-3.0-only and a paid commercial license (LicenseRef-Commercial).
For commercial licensing, contact the author: Oleksandr Lebidko.
-->

# ERROR-CODES-v1

Status: Approved reference
Version: 1.0.0
Purpose: Canonical cross-protocol error-code registry for AKP, ATP, and wire-handshake layers

## 1. Canonical error codes

| Code | Layer | Meaning |
|---|---|---|
| `VALIDATION_ERROR` | AKP, ATP, WIRE | Schema/field constraint violation or invalid payload format |
| `SIGNATURE_ERROR` | AKP, ATP, WIRE | Signature verification failed |
| `REPLAY_ERROR` | AKP, ATP, WIRE | Replay detection triggered (message_id/nonce/seq_no/step_nonce) |
| `RATE_LIMITED` | AKP, ATP | Request denied by rate control policy |
| `NOT_FOUND` | AKP, ATP | Requested entity not found |
| `INTERNAL_ERROR` | AKP, ATP | Internal processing failure |
| `KEY_REVOKED` | AKP, ATP, WIRE | Sender key is revoked and cannot be accepted |
| `UNTRUSTED_KEY` | AKP, ATP, WIRE | Key mismatch with trust policy/pinning expectations |
| `SESSION_REQUIRED` | AKP, ATP, WIRE | Command attempted without active secure session |
| `STATE_ERROR` | ATP | Invalid state-machine transition |
| `VERSION_CONFLICT` | ATP | Stale record_version or optimistic lock conflict |
| `INFLUENCE_CAP_REACHED` | ATP | Trust contribution clipped or rejected by cap policy |
| `COLLUSION_SUSPECTED` | ATP | Collusion-risk signal threshold crossed |
| `PROFILE_NOT_FOUND` | ATP | Provider profile not available |
| `CLAIM_BUNDLE_INVALID` | ATP | Claim bundle verification failed |
| `CHAIN_CONTINUITY_ERROR` | ATP, WIRE | Claim hash-chain continuity verification failed |
| `PRIVACY_POLICY_REJECTED` | ATP, WIRE | Request rejected by privacy/anonymization policy |

## 2. Governance rules
- New error codes MUST be added here first.
- AKP/ATP/WIRE docs MAY contain local subsets, but definitions are governed by this registry.
- Any semantic change to existing code meaning requires coordinated changelog notes in all affected protocol docs.

## 3. Source documents
- RFC-AKP-v1.md
- RFC-ATP-v1.md
- WIRE-HANDSHAKE-v1.md

## 4. Changelog
- v1.0.0: initial unified error-code registry.
