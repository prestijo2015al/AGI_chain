<!--
Copyright (c) 2026 Oleksandr Lebidko
SPDX-License-Identifier: AGPL-3.0-only OR LicenseRef-Commercial
Dual-licensed under AGPL-3.0-only and a paid commercial license (LicenseRef-Commercial).
For commercial licensing, contact the author: Oleksandr Lebidko.
-->

# 05 Gossip Quality Filter Flow

Status: Approved
Version: 1.0.0
Bundle baseline: v1.3.0

```mermaid
flowchart LR
    GIN[Gossip message received] --> CHK[Check hop limit, size, signature]
    CHK -->|fail| LOG[Log security event]
    CHK -->|pass| REP[Update peer delivery score]

    REP -->|good peer| RELAY[Relay to selected peers]
    REP -->|neutral| LOCAL[Store locally only]
    REP -->|bad peer| QN[Quarantine peer]

    RELAY --> TTL[Decrement TTL]
    TTL --> DONE[Stop at zero]

    QN --> RL[Apply stricter rate limits]
    RL --> OBS[Observe for recovery window]
```

Why it matters:
- Prevents spam amplification while preserving useful propagation.
- Reputation influences network influence.
