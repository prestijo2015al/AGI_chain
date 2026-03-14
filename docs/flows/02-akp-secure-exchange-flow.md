<!--
Copyright (c) 2026 Oleksandr Lebidko
SPDX-License-Identifier: AGPL-3.0-only OR LicenseRef-Commercial
Dual-licensed under AGPL-3.0-only and a paid commercial license (LicenseRef-Commercial).
For commercial licensing, contact the author: Oleksandr Lebidko.
-->

# 02 AKP Secure Exchange Flow

Status: Approved
Version: 1.0.0
Bundle baseline: v1.3.0

```mermaid
sequenceDiagram
    participant A as Agent A
    participant AKP_A as KnowledgeHouse A
    participant NET as Secure Channel
    participant AKP_B as KnowledgeHouse B
    participant HH_B as HistoryHouse B

    A->>AKP_A: Publish or Query
    AKP_A->>NET: ClientHello and AuthBind
    NET->>AKP_B: ServerHello and SecureReady

    alt Secure session established
        AKP_A->>AKP_B: Encrypted AKP envelope
        AKP_B->>AKP_B: Verify signature, replay, seq_no, schema
        alt Valid
            AKP_B->>HH_B: Persist accepted event
            AKP_B-->>AKP_A: OK
        else Invalid
            AKP_B->>HH_B: Log rejected security event
            AKP_B-->>AKP_A: SIGNATURE_ERROR or REPLAY_ERROR
        end
    else Handshake failed
        AKP_B-->>AKP_A: SESSION_REQUIRED or UNTRUSTED_KEY
    end
```

Why it matters:
- No plaintext path.
- Only validated knowledge enters local memory.
