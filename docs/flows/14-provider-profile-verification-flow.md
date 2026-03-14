<!--
Copyright (c) 2026 Oleksandr Lebidko
SPDX-License-Identifier: AGPL-3.0-only OR LicenseRef-Commercial
Dual-licensed under AGPL-3.0-only and a paid commercial license (LicenseRef-Commercial).
For commercial licensing, contact the author: Oleksandr Lebidko.
-->

# 14 Provider Profile Verification Flow

Status: Approved
Version: 1.0.0
Bundle baseline: v1.3.0

```mermaid
sequenceDiagram
    participant V as Verifier Node
    participant P as Provider Node
    participant C as Counterparty Node
    participant H as HistoryHouse

    V->>P: GET_AGENT_PROFILE(agent_node_id)
    P-->>V: Signed profile snapshot + profile_hash

    V->>P: LIST_AGENT_IMPACT(limit=100 or 1000)
    P-->>V: Anonymized impact list + claim_bundle

    V->>V: Verify provider signature and Merkle root
    V->>V: Verify claim_hash to prev_claim_hash continuity

    V->>P: VERIFY_CLAIM_BUNDLE(sample_refs)
    P->>H: Resolve sampled record_hash and proof_hash
    P-->>V: Signed verification report

    alt Deep challenge verification
        V->>C: Verify sampled attestation (minimal disclosure)
        C-->>V: Signed true/false attestation
    end

    V->>V: Accept or reject provider profile trust influence
```

Why it matters:
- Supports top-N provider impact claims without exposing sensitive counterpart identities.
- Keeps claims signed, chain-verifiable, and challenge-verifiable across nodes.
