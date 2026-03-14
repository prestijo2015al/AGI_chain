<!--
Copyright (c) 2026 Oleksandr Lebidko
SPDX-License-Identifier: AGPL-3.0-only OR LicenseRef-Commercial
Dual-licensed under AGPL-3.0-only and a paid commercial license (LicenseRef-Commercial).
For commercial licensing, contact the author: Oleksandr Lebidko.
-->

# WIRE-HANDSHAKE-v1

Status: Required before implementation
Version: 1.3.0
Purpose: Exact wire-level secure session handshake for TCP and HTTP fallback

## 1. Session goals
- Authenticated post-quantum key agreement.
- Transcript-bound identity verification.
- Deterministic key schedule and rekey semantics.

## 2. Common fields
All handshake messages include:
- protocol
- session_id
- node_id
- nonce
- timestamp
- capabilities

## 3. TCP handshake frames
1. CLIENT_HELLO
2. SERVER_HELLO
3. AUTH_BIND_CLIENT
4. AUTH_BIND_SERVER
5. SECURE_READY

### 3.1 CLIENT_HELLO
- client_ephemeral_kem_pub
- client_sig_pub
- supported_aead
- supported_kdf

### 3.2 SERVER_HELLO
- server_ephemeral_kem_pub
- server_sig_pub
- selected_aead
- selected_kdf

### 3.3 AUTH_BIND_CLIENT
- transcript_hash
- client_signature_over_transcript

### 3.4 AUTH_BIND_SERVER
- transcript_hash
- server_signature_over_transcript

### 3.5 SECURE_READY
- key_confirmation_tag

## 4. HTTP fallback handshake
- POST /akp/handshake/client-hello
- POST /akp/handshake/server-hello
- POST /akp/handshake/auth-bind-client
- POST /akp/handshake/auth-bind-server
- POST /akp/handshake/secure-ready
- POST /atp/handshake/client-hello
- POST /atp/handshake/server-hello
- POST /atp/handshake/auth-bind-client
- POST /atp/handshake/auth-bind-server
- POST /atp/handshake/secure-ready

Rules:
- Command endpoints reject requests without active secure session.
- Session id and seq_no are mandatory in every command request.
- AAD binding MUST include: protocol, command type, message_id, seq_no, session_id, node_id.
- Profile and claim verification commands MUST include challenge nonce in AAD when requesting sampled proofs.

Downgrade protection:
- `selected_aead` and `selected_kdf` MUST be included in transcript hash.
- Any mismatch between advertised and transcript-bound selected algorithms MUST abort handshake.
- Nodes MUST reject fallback to weaker algorithms than local minimum policy.

## 5. Key schedule
- shared_secret from ML-KEM-1024.
- HKDF-SHA3-512 derives:
  - c2s_aead_key
  - s2c_aead_key
  - c2s_nonce_base
  - s2c_nonce_base
- Transcript hash is bound into HKDF info labels.

### 5.1 Nonce construction
- AEAD nonce is 96-bit and MUST be derived as `nonce = nonce_base XOR encode_u96(seq_no)`.
- `encode_u96(seq_no)` MUST be big-endian zero-padded encoding of monotonically increasing `seq_no`.
- Sender and receiver MUST use direction-specific nonce bases (`c2s_nonce_base` / `s2c_nonce_base`).
- Any duplicate `seq_no` within session MUST be rejected as replay.
- On `seq_no` overflow risk, peers MUST rekey before sending next protected payload.

## 6. Rekey policy
- Rekey every 64 messages or 5 minutes, whichever comes first.
- Key update message includes old session_id, new session_id, transcript hash.
- Previous traffic keys are erased after successful key confirmation.

## 7. Sequence and replay policy
- seq_no starts at 1 and increments by 1.
- Duplicate or out-of-window seq_no is rejected.
- Nonce reuse in one session is forbidden.

## 8. Error mapping
- SESSION_REQUIRED
- UNTRUSTED_KEY
- KEY_REVOKED
- REPLAY_ERROR
- SIGNATURE_ERROR
- VALIDATION_ERROR
- PRIVACY_POLICY_REJECTED
- CHAIN_CONTINUITY_ERROR

Authoritative cross-protocol registry:
- `ERROR-CODES-v1.md`

## 9. Required tests
- Full handshake success.
- Signature mismatch abort.
- Replay AUTH_BIND abort.
- Missing SECURE_READY reject commands.
- Rekey and old-key erasure validation.

## 10. Changelog
- v1.3.0: added wire constraints for profile-claim verification challenges and related error mapping.
- v1.2.0: synchronized wire-handshake version with self-evolving trust protocol bundle.
- v1.1.4: synchronized bundle version with production logging policy hardening and docs index.
- v1.1.3: synchronized spec bundle version with replay-hardening baseline.
- v1.1.1: added deterministic AEAD nonce construction and overflow handling requirements.
- v1.1.0: unified AKP/ATP HTTP handshake endpoints, added AAD binding requirements, and explicit downgrade protection rules.
