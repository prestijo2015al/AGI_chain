<!--
Copyright (c) 2026 Oleksandr Lebidko
SPDX-License-Identifier: AGPL-3.0-only OR LicenseRef-Commercial
Dual-licensed under AGPL-3.0-only and a paid commercial license (LicenseRef-Commercial).
For commercial licensing, contact the author: Oleksandr Lebidko.
-->

# 03 ATP Trust Interaction Flow

Status: Approved
Version: 1.0.0
Bundle baseline: v1.3.0

```mermaid
stateDiagram-v2
    [*] --> requested: START_INTERACTION
    requested --> sent: CONFIRM_SENT + provider signature
    sent --> received: CONFIRM_RECEIVED + requester signature
    received --> reviewed: LEAVE_REVIEW

    requested --> [*]: reject invalid transition
    sent --> [*]: reject replay or stale version
    received --> [*]: reject missing signature

    reviewed --> [*]: verify interaction and persist
```

Why it matters:
- Trust is built from cryptographic proof of real interaction steps.
- Invalid or partial interactions do not become trusted evidence.
