<!--
Copyright (c) 2026 Oleksandr Lebidko
SPDX-License-Identifier: AGPL-3.0-only OR LicenseRef-Commercial
Dual-licensed under AGPL-3.0-only and a paid commercial license (LicenseRef-Commercial).
For commercial licensing, contact the author: Oleksandr Lebidko.
-->

# 10 Reviewer Weight and Vesting Flow

Status: Approved
Version: 1.0.0
Bundle baseline: v1.3.0

```mermaid
flowchart TD
    RV[New review arrives] --> ID[Identify reviewer node]
    ID --> CAL[Load reviewer calibration accuracy]
    CAL --> W[Compute reviewer_weight 0..1]

    W --> VEST[Load reviewer vesting state]
    VEST --> VF[Compute vesting_factor]

    VF --> PAIR[Get pair review count k]
    PAIR --> PD[Compute pair_decay k]

    PD --> RAW[Calculate raw trust_delta]
    RAW --> CAP[Apply daily influence cap]
    CAP --> OUT[Persist capped trust_delta and factors]

    OUT --> RANK[Update target trust and ranking signals]
```

Why it matters:
- New or noisy reviewers cannot dominate trust quickly.
- Repeated mutual boosting between same peers loses impact.
