<!--
Copyright (c) 2026 Oleksandr Lebidko
SPDX-License-Identifier: AGPL-3.0-only OR LicenseRef-Commercial
Dual-licensed under AGPL-3.0-only and a paid commercial license (LicenseRef-Commercial).
For commercial licensing, contact the author: Oleksandr Lebidko.
-->

# 08 Abuse and Quarantine Flow

Status: Approved
Version: 1.0.0
Bundle baseline: v1.3.0

```mermaid
flowchart LR
    REQ[Incoming request] --> LIM{Rate limit exceeded}
    LIM -->|yes| RL[RATE_LIMITED response]
    LIM -->|no| VAL[Run protocol validation]

    VAL -->|invalid signature or replay| PEN[Increase peer penalty score]
    PEN --> THR{Penalty threshold reached}
    THR -->|yes| Q[Apply quarantine]
    THR -->|no| OBS[Continue monitored mode]

    Q --> LOG[Log quarantine_applied security event]
    Q --> STRICT[Stricter limits and reduced relay rights]

    OBS --> DECAY[Penalty decay over time for good behavior]
    DECAY --> REC{Recovered score}
    REC -->|yes| NORMAL[Return to normal limits]
```

Why it matters:
- Bad actors are isolated without stopping the whole network.
- Honest peers can recover from temporary faults.
