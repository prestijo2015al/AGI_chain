<!--
Copyright (c) 2026 Oleksandr Lebidko
SPDX-License-Identifier: AGPL-3.0-only OR LicenseRef-Commercial
Dual-licensed under AGPL-3.0-only and a paid commercial license (LicenseRef-Commercial).
For commercial licensing, contact the author: Oleksandr Lebidko.
-->

# 15 Profile Sampling Policy Flow

Status: Approved
Version: 1.0.0
Bundle baseline: v1.3.0

```mermaid
flowchart TD
    START[Provider profile verification request] --> RISK[Compute risk tier]
    RISK --> TIER{low or medium or high or critical}

    TIER --> LOW[Sample k=5 claims]
    TIER --> MED[Sample k=20 claims and 2 attestations]
    TIER --> HIGH[Sample k=100 claims and 10 attestations]
    TIER --> CRIT[Verify full bundle and continuity range]

    LOW --> CHECK[Verify signature, merkle, continuity]
    MED --> CHECK
    HIGH --> CHECK
    CRIT --> CHECK

    CHECK --> RES{pass or soft-fail or hard-fail}
    RES --> PASS[Apply trust weight]
    RES --> SOFT[No trust increase and retry later]
    RES --> HARD[Apply penalty and trust freeze]

    HARD --> AUDIT[Persist incident and operator review]
    PASS --> AUDIT
    SOFT --> AUDIT
```

Why it matters:
- Gives deterministic and cost-aware verification behavior.
- Prevents expensive full checks for every request while preserving fraud detection.
