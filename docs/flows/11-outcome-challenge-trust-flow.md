<!--
Copyright (c) 2026 Oleksandr Lebidko
SPDX-License-Identifier: AGPL-3.0-only OR LicenseRef-Commercial
Dual-licensed under AGPL-3.0-only and a paid commercial license (LicenseRef-Commercial).
For commercial licensing, contact the author: Oleksandr Lebidko.
-->

# 11 Outcome and Challenge Trust Flow

Status: Approved
Version: 1.0.0
Bundle baseline: v1.3.0

```mermaid
flowchart LR
    SOL[Solution applied] --> MET[Measure before and after metrics]
    MET --> OUT[SUBMIT_OUTCOME with proof_hash]

    OUT --> VAL{Proof and linkage valid}
    VAL -->|no| REJ[Reject outcome contribution]
    VAL -->|yes| U1[Compute outcome_score]

    CH[Challenge execution] --> RES[SUBMIT_CHALLENGE_RESULT]
    RES --> CHV{Challenge approved}
    CHV -->|no| REJ2[Reject challenge contribution]
    CHV -->|yes| U2[Compute challenge_score]

    U1 --> DELTA[Aggregate trust_delta]
    U2 --> DELTA
    DELTA --> CAP[Apply influence cap and penalties]
    CAP --> PERSIST[Persist REPUTATION_UPDATE]
```

Why it matters:
- Trust is tied to measurable utility, not only social voting.
- Challenge sets provide objective quality pressure.
