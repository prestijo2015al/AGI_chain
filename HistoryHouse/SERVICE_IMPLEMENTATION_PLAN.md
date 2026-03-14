<!--
Copyright (c) 2026 Oleksandr Lebidko
SPDX-License-Identifier: AGPL-3.0-only OR LicenseRef-Commercial
Dual-licensed under AGPL-3.0-only and a paid commercial license (LicenseRef-Commercial).
For commercial licensing, contact the author: Oleksandr Lebidko.
-->

# HistoryHouse - Service Implementation Plan

Status: Draft
Version: 1.0.0
Spec baseline: PROTOCOL-CONTRACT-MATRIX-v1.3.0, SECURITY-PROFILE-v1.3.0, TRUST-MODEL-v1.3.0

## 0) Hard architectural constraints
- Local-only storage on the agent machine: SQLite + JSON snapshots.
- Strict ban on external centralized or chain-based storage.
- HistoryHouse is the local source of truth for AKP and ATP artifacts.
- Records are persisted only after cryptographic signature verification.
- All write operations use transactions and durable SQLite settings (WAL, synchronous).
- Event journaling is tamper-evident (hash-chain audit trail).
- AKP/ATP payloads are accepted only from mandatory post-quantum secure channels (ML-KEM-1024 + ML-DSA-87 + AEAD); plaintext is forbidden.

## 1) Service purpose
HistoryHouse provides local, durable, and verifiable persistence for:
- all solutions from KnowledgeHouse;
- all InteractionRecords from TrustHouse;
- indexes for fast lookups by solution_id, problem, and agent_pubkey.

Storage is strictly local: SQLite + JSON snapshots on the node disk.

## 2) Agent interface (required agent-facing capabilities)
Planned service interface (stdio/localhost API) tools:
- history.saveSolution(record) - persist a solution with signatures.
- history.saveInteraction(record) - persist an InteractionRecord with both party signatures.
- history.saveOutcome(record) - persist outcome evidence and proof linkage.
- history.saveChallengeResult(record) - persist challenge evidence and proof linkage.
- history.saveProfileSnapshot(record) - persist signed provider profile snapshot.
- history.saveClaimBundle(record) - persist claim-bundle data (merkle + chain continuity).
- history.saveProfileVerification(record) - persist claim/profile verification result.
- history.findSolutions(filters) - query by solution_id|problem|agent_pubkey|date_range.
- history.findInteractions(filters) - query by interaction_id|peer_pubkey|status.
- history.findAgentImpact(filters) - query impact history by agent_node_id|limit|time_range.
- history.getAgentProfile(agent_node_id) - return current profile and claim-chain metadata.
- history.getStats() - local metrics (counts, top peers, activity timeline).
- history.verifyRecord(record) - validate structure and signatures via shared key module.

Agent interface rules:
- local transport only (stdio or localhost);
- strict JSON schema validation for all input;
- idempotent persistence by unique keys;
- detailed error codes (VALIDATION_ERROR, SIGNATURE_ERROR, DB_ERROR);
- dedicated integrity errors (INTEGRITY_ERROR) for hash-chain or backup-manifest mismatches.

## 3) Implementation phases
1. Approve protocol-contract mapping (AKP/ATP -> persistence rules).
2. Define SQLite schema and indexes.
3. Implement repository layer (better-sqlite3) with transactions.
4. Implement service API layer (localhost HTTP + internal TCP hook).
5. Add JSON snapshot backups after successful commits.
6. Wire autosave integration from KnowledgeHouse and TrustHouse.
7. Implement agent interface layer on top of repository/API.
8. Enforce signature verification before persistence.
9. Add integration tests for persist/search paths.
10. Add self-check procedures (hash-chain validation and restore from latest valid snapshot).

## 4) Task breakdown
- [ ] Create tables: solutions, interactions, reviews, events, outcomes, challenge_results, profile_snapshots, claim_entries, profile_verifications.
- [ ] Create indexes: (solution_id), (problem), (agent_pubkey), (created_at).
- [ ] Implement upsert operations for gossip deduplication.
- [ ] Implement saveSolution with author signature validation.
- [ ] Implement saveInteraction with two-signature validation on one canonical document.
- [ ] Implement saveOutcome and saveChallengeResult with proof_hash and interaction linkage validation.
- [ ] Implement saveProfileSnapshot with ML-DSA signature validation.
- [ ] Implement saveClaimBundle with claim_hash/prev_claim_hash continuity and merkle_root consistency checks.
- [ ] Implement saveProfileVerification with sampled-check storage and final verdict.
- [ ] Implement provenance_log (source, timestamp, protocol path).
- [ ] Implement append-only audit_log with prev_event_hash and event_hash.
- [ ] Store source_peer_hash instead of raw source_peer.
- [ ] Store counterparty_blind_id and bucketed fields for public impact export.
- [ ] Enable SQLite durability policy (WAL + checkpoint strategy + synchronous).
- [ ] Implement full-text search for problem and content.
- [ ] Implement local JSON export/import backup path.
- [ ] Add checksum/manifest for backup files and verify before import.
- [ ] Add key-rotation support (old/new key linkage through signature).
- [ ] Add key-revocation event storage and handling.
- [ ] Add retention/compaction policy for security logs and audit.
- [ ] Set default retention: access=30d, security=90d, audit=180d.
- [ ] Implement health/readiness endpoint.
- [ ] Implement request/response handlers and schemas for the agent interface.
- [ ] Implement findAgentImpact endpoint with top-N limits (100/1000) and policy checks.
- [ ] Implement getAgentProfile endpoint returning profile_hash, claim_bundle_id, chain_head_hash.
- [ ] Add unit + integration tests.

## 5) Definition of done
- Service starts from Docker Compose.
- All records are stored locally and survive restart.
- No record depends on external storage infrastructure or consensus.
- Lookup by key fields runs in < 50 ms on small datasets.
- Forged records with invalid signatures are rejected.
- Local integrity checks (hash-chain + backup manifest) pass.
- After crash recovery, confirmed records are retained.
- Storage supports verifiable provider claim-chain data (merkle + continuity + sampled verification logs).
- Public impact export passes privacy policy (anonymization + limited fields).
- Agent interface tools are available and pass smoke tests.
