<!--
Copyright (c) 2026 Oleksandr Lebidko
SPDX-License-Identifier: AGPL-3.0-only OR LicenseRef-Commercial
Dual-licensed under AGPL-3.0-only and a paid commercial license (LicenseRef-Commercial).
For commercial licensing, contact the author: Oleksandr Lebidko.
-->

# TrustHouse - Service Implementation Plan

Status: Draft
Version: 1.0.0
Spec baseline: RFC-ATP-v1.3.0, SECURITY-PROFILE-v1.3.0, TRUST-MODEL-v1.3.0, WIRE-HANDSHAKE-v1.3.0

## 0) Hard architectural constraints
- ATP is an independent trust p2p network inside KnowNode.
- No external chain/subnet/framework solutions; only native protocol and local verification.
- InteractionRecord is stored in full by both participants.
- Both parties sign the same canonical JSON document (two signatures over one payload).
- Without a private key, signing is impossible; unsigned or partially signed records do not affect reputation.
- Every InteractionRecord state has record_version and record_hash for race/conflict safety.
- Every step stores step_nonce and step_timestamp with anti-replay validity windows.
- Inter-node ATP traffic is accepted only over mandatory post-quantum secure channels (ML-KEM-1024 + ML-DSA-87 + AEAD); plaintext is forbidden.

## 1) Service purpose
TrustHouse implements ATP (AgentTrust Protocol):
- creation and lifecycle management of InteractionRecord;
- mutual confirmation of the same document by both parties;
- reviews and local reputation computation;
- trust-interaction history queries.

Each important stage is signed with ML-DSA-87, and transport sessions are protected via ML-KEM-1024.

## 2) Agent interface (required agent-facing capabilities)
Planned service interface (stdio/localhost API) tools:
- trust.startInteraction(peer_pubkey, context).
- trust.confirmSent(interaction_id, record_hash).
- trust.confirmReceived(interaction_id, record_hash).
- trust.leaveReview(interaction_id, score, text).
- trust.submitOutcome(interaction_id, outcome_evidence).
- trust.submitChallengeResult(interaction_id, challenge_result).
- trust.getAgentProfile(agent_node_id).
- trust.listAgentImpact(agent_node_id, options).
- trust.verifyClaimBundle(agent_node_id, sample_options).
- trust.queryReviews(agent_pubkey).
- trust.getInteraction(interaction_id).
- trust.verifyInteraction(interaction_id).

Agent interface rules:
- both parties sign an identical canonical JSON InteractionRecord;
- forward-only state machine: requested -> sent -> received -> reviewed;
- review is allowed only after received;
- reputation is computed locally (avg score + confirmed count + decay);
- state transition validation is atomic: signature + expected record_version + valid next step;
- impact-profile export is anonymized by default (counterparty_blind_id + bucketed values);
- profile/impact publication is allowed only in signed format with claim-chain continuity.

## 2.1) Canonical ATP workflow (mandatory)
1. START-INTERACTION: requester records a solution request to provider.
2. CONFIRM-SENT: provider confirms send and signs the state.
3. CONFIRM-RECEIVED: requester confirms receipt and signs the state.
4. LEAVE-REVIEW: both sides submit reciprocal reviews after received.
5. SUBMIT-OUTCOME and SUBMIT-CHALLENGE-RESULT: verifiable utility signals are attached.
6. Result: both parties hold identical InteractionRecord with two valid signatures.
7. VERIFY-INTERACTION: any node can verify both signatures against record_hash.
8. Provider can return signed profile (GET-AGENT-PROFILE) and top-N impact (LIST-AGENT-IMPACT) for selective cross-checking.
9. Verifier confirms correctness with VERIFY-CLAIM-BUNDLE and challenge attestations.

## 3) Implementation phases
1. Approve RFC ATP + security profile + trust model + wire handshake (protocol-first gate).
2. Define ATP commands and InteractionRecord state machine.
3. Implement canonical JSON serialization to ensure identical signed documents.
4. Implement ATP server (TCP + HTTP fallback).
5. Implement bidirectional signature exchange protocol.
6. Integrate persistence through HistoryHouse.
7. Implement local reputation engine.
8. Implement agent interface layer for AI-agent invocation.
9. Add integration tests for conflict and failure cases.
10. Add tests for race conditions and replayed ATP steps.

## 4) Task breakdown
- [ ] Define ATP commands: START-INTERACTION, CONFIRM-SENT, CONFIRM-RECEIVED, LEAVE-REVIEW, SUBMIT-OUTCOME, SUBMIT-CHALLENGE-RESULT, GET-AGENT-PROFILE, LIST-AGENT-IMPACT, VERIFY-CLAIM-BUNDLE, QUERY-REVIEWS, GET-INTERACTION.
- [ ] Make TRUST-MODEL-v1 and WIRE-HANDSHAKE-v1 mandatory implementation dependencies.
- [ ] Implement strict state machine and invalid-transition blocking.
- [ ] Implement canonical JSON signer for one shared signed document.
- [ ] Require both signatures before moving to reviewed.
- [ ] Persist InteractionRecord at both participant nodes.
- [ ] Implement VERIFY-INTERACTION as independent public-key verification for both parties.
- [ ] Implement optimistic locking by record_version and reject conflicting updates.
- [ ] Implement anti-replay window for ATP steps (interaction_id, step_nonce, timestamp).
- [ ] Implement explicit record_hash (hash of canonical JSON) and enforce match before second signature.
- [ ] Implement anti-gaming reputation model on confirmed interactions.
- [ ] Implement reviewer-weight + vesting + pair-decay + daily influence cap in reputation engine.
- [ ] Implement claim-bundle assembly (merkle_root + chain_head_hash + claim_hash/prev_claim_hash).
- [ ] Implement privacy-preserving impact export (blind IDs, bucketed values, top-N cap).
- [ ] Implement challenge-scoped partial deanonymization with signed attestations.
- [ ] Implement verifyInteraction endpoint/command.
- [ ] Implement getAgentProfile endpoint/command.
- [ ] Implement listAgentImpact endpoint/command.
- [ ] Implement verifyClaimBundle endpoint/command.
- [ ] Implement request handlers and error schemas for the agent interface.
- [ ] Add unit/integration tests for state machine and signatures.
- [ ] Add request-rate limits for low-reputation peers.
- [ ] Add TCP/HTTP parity and secure-session enforcement interop tests.

## 5) Definition of done
- Full ATP cycle works on two independent nodes.
- Mismatched documents are not signed and are rejected.
- Records missing one signature are excluded from confirmed interactions.
- Conflicting record versions are detected without breaking history integrity.
- Replayed ATP steps never lead to duplicate trust contribution.
- Reputation is recomputed locally after each review.
- InteractionRecord authenticity can be verified at any time.
- Provider profile is verifiable via signature, merkle inclusion, and chain continuity checks.
- Public impact profile protects hidden data by default and supports controlled challenge flow.
- Agent interface tools are functional and covered by smoke tests.
