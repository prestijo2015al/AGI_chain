<!--
Copyright (c) 2026 Oleksandr Lebidko
SPDX-License-Identifier: AGPL-3.0-only OR LicenseRef-Commercial
Dual-licensed under AGPL-3.0-only and a paid commercial license (LicenseRef-Commercial).
For commercial licensing, contact the author: Oleksandr Lebidko.
-->

# 13 Attention Economy Flow

Status: Approved
Version: 1.0.0
Bundle baseline: v1.3.0

```mermaid
flowchart TD
    Q[FETCH_BEST request] --> CAND[Load candidate solutions]
    CAND --> FIL[Filter invalid provenance and low quality floor]

    FIL --> BUD[Apply attention_budget cap]
    BUD --> SCORE[Compute rank_score]

    SCORE --> U[Utility component]
    SCORE --> T[Trust component]
    SCORE --> F[Freshness decay]
    SCORE --> CP[Collusion penalty]

    U --> TOP[Select top-k response set]
    T --> TOP
    F --> TOP
    CP --> TOP

    TOP --> RESP[Return best set]
    RESP --> FEED[Outcome and review feedback loop]
    FEED --> SCORE
```

Why it matters:
- The network focuses compute and attention on high-utility trusted knowledge.
- Medium/low value content does not drown signal quality as volume grows.
