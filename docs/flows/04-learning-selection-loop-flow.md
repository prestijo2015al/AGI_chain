<!--
Copyright (c) 2026 Oleksandr Lebidko
SPDX-License-Identifier: AGPL-3.0-only OR LicenseRef-Commercial
Dual-licensed under AGPL-3.0-only and a paid commercial license (LicenseRef-Commercial).
For commercial licensing, contact the author: Oleksandr Lebidko.
-->

# 04 Learning and Selection Loop Flow

Status: Approved
Version: 1.0.0
Bundle baseline: v1.3.0

```mermaid
flowchart TD
    IN[Incoming solutions from peers] --> V[Validate cryptography and schema]
    V -->|invalid| R[Reject and security log]
    V -->|valid| S[Store candidate solution]

    S --> T[Attach trust signals from ATP]
    T --> Q[Compute quality score]

    Q -->|high score| B[Promote to best set]
    Q -->|mid score| K[Keep as candidate]
    Q -->|low score| D[Decay visibility and ranking]

    B --> U[More frequently returned by FETCH_BEST]
    K --> U
    D --> E[Eventually pruned by retention and compaction]

    U --> FB[New interactions and reviews]
    FB --> T
```

Why it matters:
- Best knowledge accumulates via positive verified outcomes.
- Weak or harmful knowledge naturally loses priority and expires.
