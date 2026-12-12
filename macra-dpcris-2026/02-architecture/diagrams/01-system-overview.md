# 01. System Overview: Five Operational Layers

Shows how the five MACRA-required layers connect, and where data flows between them.

```mermaid
flowchart TB
  subgraph L1["Layer 1: Capture (Field Application)"]
    A1["Agent Android App"]
    A2["QR / Barcode Generator and Scanner"]
    A3[("Encrypted Local DB (SQLCipher)")]
    A4["Offline Event Queue"]
    A1 --> A2
    A1 --> A3
    A3 --> A4
  end

  subgraph L2["Layer 2: Engine (Core Platform Backend)"]
    API["Core API Gateway"]
    IAM["Identity and Access (RBAC, MFA, Tenants)"]
    PARCEL["Parcel Registry and Tracking"]
    COMP["Compliance and Tariff Engine"]
    SLA["Service Standards Engine"]
    BUS{{"Event Bus"}}
    DB[("PostgreSQL with Row-Level Security")]
    API --> IAM
    API --> PARCEL
    PARCEL --> COMP
    PARCEL --> SLA
    PARCEL --> DB
    PARCEL --> BUS
  end

  subgraph L3["Layer 3: Bridge (API Integration)"]
    GW["Integration Gateway (Versioned REST APIs)"]
    CSV["CSV Import and Validation"]
    MAP["Schema Mapping to DPCRIS Schema"]
    LIC["MACRA Licensing Connector (Mock)"]
    GW --> MAP
    CSV --> MAP
  end

  subgraph L4["Layer 4: Connect (End-User Tracking)"]
    NOTIF["Notification and Consent Service"]
    CHAT["Identity-Verified AI Chatbot"]
    CAPP["Consumer Apps (Android and iOS)"]
    MSG["SMS / WhatsApp / Email Gateways"]
    NOTIF --> MSG
  end

  subgraph L5["Layer 5: Response (Regulatory Oversight)"]
    DASH["Command Centre Web Dashboard"]
    ALERT["Alerting and AI Guardrails"]
    OFF["Officer Mobile App"]
    AUD[("Immutable Audit Log")]
    ALERT --> DASH
    ALERT --> OFF
  end

  OPS["External Operator Systems"]
  MACRA["MACRA Licensing System"]

  A4 -- "Sync over TLS" --> API
  OPS --> GW
  OPS --> CSV
  MAP --> API
  LIC --> MACRA
  COMP --> LIC
  BUS --> NOTIF
  BUS --> ALERT
  CAPP --> API
  CHAT --> API
  DASH --> API
  API --> AUD
  ALERT --> AUD
```

## Notes

- Every request passes through the Core API Gateway, where authentication, tenant resolution and rate limiting happen.
- The Event Bus decouples tracking from notifications and alerting, so slow downstream services never block field agents.
- The MACRA Licensing Connector is mocked for the competition; the real system replaces it by swapping the adapter.
