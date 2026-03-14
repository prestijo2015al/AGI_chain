<!--
Copyright (c) 2026 Oleksandr Lebidko
SPDX-License-Identifier: AGPL-3.0-only OR LicenseRef-Commercial
Dual-licensed under AGPL-3.0-only and a paid commercial license (LicenseRef-Commercial).
For commercial licensing, contact the author: Oleksandr Lebidko.
-->

# 12 Anti-Collusion and Sybil Flow

Status: Approved
Version: 1.0.0
Bundle baseline: v1.3.0

```mermaid
flowchart TD
    EVT[Trust-impacting events stream] --> G[Build reciprocal vote graph]
    G --> D[Compute dense cluster and reciprocity features]
    D --> C{Collusion risk above threshold}

    C -->|yes| DW[Apply collusion_penalty]
    DW --> Q1[Optional quarantine for scoring path]
    C -->|no| OK[Normal trust processing]

    EVT --> N[Track new identity bursts]
    N --> S{Sybil suspicion threshold reached}
    S -->|yes| F[Freeze or cap trust influence]
    S -->|no| OK

    Q1 --> LOG[Log collusion_suspected]
    F --> LOG2[Log sybil_suspected]
```

Why it matters:
- Dense self-promotion rings lose impact.
- Burst unknown identities cannot rapidly inflate each other.
