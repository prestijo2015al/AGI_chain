<!--
Copyright (c) 2026 Oleksandr Lebidko
SPDX-License-Identifier: AGPL-3.0-only OR LicenseRef-Commercial
Dual-licensed under AGPL-3.0-only and a paid commercial license (LicenseRef-Commercial).
For commercial licensing, contact the author: Oleksandr Lebidko.
-->

# 09 End to End Agent Cycle Flow

Status: Approved
Version: 1.0.0
Bundle baseline: v1.3.0

```mermaid
flowchart TD
    P[Agent has a new problem] --> Q[QUERY_PROBLEM or FETCH_BEST]
    Q --> R[Receive candidate solutions]
    R --> V[Verify signatures, trust, and freshness]

    V -->|insufficient quality| ALT[Try additional peers]
    V -->|sufficient quality| USE[Apply selected solution]

    USE --> OUT[Measure outcome metrics]
    OUT --> PUB[PUBLISH_SOLUTION refinement]
    OUT --> ATP[Create ATP interaction and reviews]

    PUB --> HH[Persist to HistoryHouse]
    ATP --> HH

    HH --> LEARN[Recompute local rankings and reputation]
    LEARN --> NEXT[Better decisions for next problem]
    NEXT --> P
```

Why it matters:
- Agents continuously improve from verified outcomes.
- Good knowledge and trustworthy peers gain influence over time.
