<!--
Copyright (c) 2026 Oleksandr Lebidko
SPDX-License-Identifier: AGPL-3.0-only OR LicenseRef-Commercial
Dual-licensed under AGPL-3.0-only and a paid commercial license (LicenseRef-Commercial).
For commercial licensing, contact the author: Oleksandr Lebidko.
-->

# 01 System Context Flow

Status: Approved
Version: 1.0.0
Bundle baseline: v1.3.0

```mermaid
flowchart LR
    A[Agent Node] --> KH[KnowledgeHouse AKP]
    A --> TH[TrustHouse ATP]
    A --> HH[HistoryHouse]

    KH <--> P2P[P2P Network]
    TH <--> P2P

    KH --> HH
    TH --> HH

    HH --> IDX[Local Index and Search]
    HH --> AUD[Audit Hash Chain]
    HH --> BAK[Snapshot and Backup]

    P2P --> PEERS[Other Agent Nodes]
    PEERS --> P2P

    classDef core fill:#e7f4ff,stroke:#1f6feb,stroke-width:1px;
    classDef sec fill:#fff4e5,stroke:#9a6700,stroke-width:1px;
    class KH,TH,HH core;
    class AUD,BAK sec;
```

Why it matters:
- Clear separation of knowledge exchange, trust verification, and durable memory.
- Learning quality is constrained by trust and persistence, not by raw volume.
