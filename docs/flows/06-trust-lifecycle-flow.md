<!--
Copyright (c) 2026 Oleksandr Lebidko
SPDX-License-Identifier: AGPL-3.0-only OR LicenseRef-Commercial
Dual-licensed under AGPL-3.0-only and a paid commercial license (LicenseRef-Commercial).
For commercial licensing, contact the author: Oleksandr Lebidko.
-->

# 06 Trust Lifecycle Flow

Status: Approved
Version: 1.0.0
Bundle baseline: v1.3.0

```mermaid
flowchart TD
    FC[First contact] --> POL{Policy}
    POL -->|allowlist| WL[Check allowlist entry]
    POL -->|tofu+pinning| PIN[Pin node identity and key fingerprints]

    WL -->|missing| REJ[Reject UNTRUSTED_KEY]
    WL -->|present| ACC[Accept session]
    PIN --> ACC

    ACC --> ROT{Rotation event}
    ROT -->|yes| VR[Verify old+new signatures and trust_epoch]
    VR -->|valid| UPD[Update pinned keys]
    VR -->|invalid| REJ2[Reject and log stale or invalid rotation]

    ACC --> REV{Revocation event}
    REV -->|yes| VV[Verify revocation signature and trust_epoch]
    VV -->|valid| BL[Block revoked keys immediately]
    VV -->|invalid| REJ3[Reject and log]
```

Why it matters:
- Trust can evolve safely without losing anti-rollback guarantees.
- Compromised keys can be removed quickly across peers.
