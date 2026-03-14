<!--
Copyright (c) 2026 Oleksandr Lebidko
SPDX-License-Identifier: AGPL-3.0-only OR LicenseRef-Commercial
Dual-licensed under AGPL-3.0-only and a paid commercial license (LicenseRef-Commercial).
For commercial licensing, contact the author: Oleksandr Lebidko.
-->

# Docs Index

Status: Canonical documentation map
Version: 1.3.2
Purpose: Single index for specification bundle, dependencies, and naming notes

## 1. Canonical spec bundle (v1.3.0)
- RFC-AKP-v1.md
- RFC-ATP-v1.md
- SECURITY-PROFILE-v1.md
- WIRE-HANDSHAKE-v1.md
- TRUST-MODEL-v1.md
- PROTOCOL-CONTRACT-MATRIX-v1.md
- GO-LIVE-CHECKLIST-v1.md

## 1.1 Operational policy set
- PROFILE-VERIFICATION-POLICY-v1.md
- OPERATOR-RUNBOOK-v1.md

## 1.2 Flow diagrams
- flows/INDEX.md

## 1.3 Cross-protocol reference
- ERROR-CODES-v1.md

## 2. Dependency map
- RFC-AKP-v1.md -> SECURITY-PROFILE-v1.md, TRUST-MODEL-v1.md, WIRE-HANDSHAKE-v1.md, PROTOCOL-CONTRACT-MATRIX-v1.md
- RFC-ATP-v1.md -> SECURITY-PROFILE-v1.md, TRUST-MODEL-v1.md, WIRE-HANDSHAKE-v1.md, PROTOCOL-CONTRACT-MATRIX-v1.md
- SECURITY-PROFILE-v1.md -> baseline policy for all protocol specs
- WIRE-HANDSHAKE-v1.md -> transport/session contract for AKP and ATP
- ERROR-CODES-v1.md -> canonical cross-protocol error-code registry for AKP, ATP, and WIRE-HANDSHAKE
- TRUST-MODEL-v1.md -> first-contact trust, pinning, rotation, revocation lifecycle
- PROTOCOL-CONTRACT-MATRIX-v1.md -> persistence and reject/logging contract
- GO-LIVE-CHECKLIST-v1.md -> deployment gate for all above docs
- PROFILE-VERIFICATION-POLICY-v1.md -> operational verification sampling policy for provider profile claims
- OPERATOR-RUNBOOK-v1.md -> incident response and operational controls for production trust workflow

## 3. Naming note
- Canonical service name: KnowledgeHouse.
- Repository directory name is aligned: KnowledgeHouse/.
- Legacy misspelled path variants for this service name are deprecated and MUST NOT be used in new references (only `KnowledgeHouse/` is valid).

## 4. Change policy
- Patch update (x.y.Z): wording clarification, non-breaking policy tightening.
- Minor update (x.Y.z): new mandatory field/rule with migration notes.
- Any change to transport, replay keys, or error-code contract requires coordinated update across all canonical spec bundle docs.

## 4.1 Status lifecycle
- Draft: open for normative edits.
- Approved: implementation baseline, changes require review note.
- Locked: release baseline, only emergency/security patches.

## 4.2 Version alignment model
- `bundle_version`: protocol baseline version for canonical spec bundle (currently `v1.3.0`).
- `doc_version`: local revision of each document.
- `minimum_required_operational_revisions`: `PROFILE-VERIFICATION-POLICY >= v1.0.0`, `OPERATOR-RUNBOOK >= v1.0.0`, `flows/INDEX >= v1.0.0`.
- `index_patch_version`: docs index and operational docs MAY advance by patch version for governance/operational clarifications while `bundle_version` remains unchanged.
- "All docs versions aligned" means:
	- every canonical bundle document is compatible with current `bundle_version`;
	- operational docs (`PROFILE-VERIFICATION-POLICY`, `OPERATOR-RUNBOOK`, `flows/INDEX`) satisfy `minimum_required_operational_revisions`;
	- patch-level operational/index revisions do not alter protocol-wire compatibility unless `bundle_version` is updated;
	- production baseline statuses are not lower than Approved (Approved or Locked).

## 5. Changelog
- v1.3.2: added explicit operational minimum revisions and production status floor (Approved/Locked) to version alignment model.
- v1.3.1: added operational policy set (profile verification policy and operator runbook) and status lifecycle model.
- v1.3.0: synchronized index with verifiable provider profile and claim-chain extension.
- v1.2.0: synchronized index with self-evolving trust protocol hardening bundle.
- v1.1.5: added flow-diagram documentation set in docs/flows with dedicated index.
- v1.1.4: initial index file with dependency map and naming policy note.
