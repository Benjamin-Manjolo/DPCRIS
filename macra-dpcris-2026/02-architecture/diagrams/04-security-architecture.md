# 04. Security Architecture and Trust Boundaries

Shows trust zones, where each control is enforced, and how tenant data is isolated.

```mermaid
flowchart LR
  subgraph Z1["Zone 1: Untrusted (Devices and Internet)"]
    AG["Agent App"]
    CA["Consumer Apps"]
    OP["Operator Systems"]
    OF["Officer Browser / App"]
  end

  subgraph Z2["Zone 2: Edge (Public Entry Point)"]
    WAF["WAF and DDoS Protection"]
    TLS["TLS 1.3 Termination"]
    RL["Rate Limiter"]
  end

  subgraph Z3["Zone 3: Application (Private Network)"]
    AUTH["Auth Service (OAuth2, OTP, MFA)"]
    API["Core API (RBAC checked on every endpoint)"]
    SVC["Domain Services"]
    AI["AI Service (verified-identity gate)"]
  end

  subgraph Z4["Zone 4: Data (Restricted)"]
    PG[("PostgreSQL with RLS (tenant_id enforced)")]
    ENC["Field-Level Encryption (KMS keys)"]
    AUD[("Append-only Hash-chained Audit Log")]
    BK[("Encrypted Backups")]
  end

  SEC["Secrets Vault"]
  MON["Monitoring and Alerting"]

  AG --> WAF
  CA --> WAF
  OP --> WAF
  OF --> WAF
  WAF --> TLS --> RL --> API
  API --> AUTH
  API --> SVC
  API --> AI
  SVC --> ENC --> PG
  SVC --> AUD
  PG --> BK
  API -. "reads secrets" .-> SEC
  SVC -. "reads secrets" .-> SEC
  API --> MON
  AUD --> MON
```

## Control checklist (for the SSP)

| Control | Where it is enforced |
|---|---|
| Tenant isolation | Row-level security in PostgreSQL, plus automated cross-tenant tests |
| RBAC | Core API middleware, on every endpoint |
| MFA | Auth service, mandatory for officers and operator admins |
| Encryption in transit | TLS 1.3 at the edge, certificate pinning in mobile apps |
| Encryption at rest | Database and backup encryption, field-level encryption for contacts, encrypted device storage |
| Rate limiting | Edge limiter, stricter on auth and chatbot endpoints |
| Audit log | Append-only, hash-chained, integrity-checked on a schedule |
| Secrets | Vault or environment injection, never in source control |
| AI safety | Chatbot works only after identity verification; cannot execute regulatory actions |
