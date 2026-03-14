<!--
Copyright (c) 2026 Oleksandr Lebidko
SPDX-License-Identifier: AGPL-3.0-only OR LicenseRef-Commercial
Dual-licensed under AGPL-3.0-only and a paid commercial license (LicenseRef-Commercial).
For commercial licensing, contact the author: Oleksandr Lebidko.
-->

# 07 Persistence Audit Recovery Flow

Status: Approved
Version: 1.0.0
Bundle baseline: v1.3.0

```mermaid
flowchart TD
    EVT[Accepted protocol event] --> TX[Start SQLite transaction]
    TX --> W1[Write domain record]
    W1 --> W2[Write provenance]
    W2 --> W3[Append audit hash-chain event]
    W3 --> COMMIT[Commit transaction]

    COMMIT --> SNAP[Optional snapshot update]
    SNAP --> MAN[Update backup manifest and checksums]

    START[Node startup] --> INT[Verify audit hash-chain integrity]
    INT -->|ok| READY[Serve requests]
    INT -->|failed| DEG[Mark degraded mode]
    DEG --> RESTORE[Load last valid snapshot]
    RESTORE --> VERIFY[Re-verify checksums and manifests]
    VERIFY --> READY
```

Why it matters:
- Durable local state survives failures.
- Tamper evidence is preserved by chained audit hashes.
