# 03. Multi-Tenant Data Model (ERD)

Every tenant-owned table carries `tenant_id`, enforced by PostgreSQL row-level security.

```mermaid
erDiagram
  TENANT ||--o{ APP_USER : has
  TENANT ||--o{ PARCEL : owns
  TENANT ||--o{ LICENCE_SNAPSHOT : has
  TENANT ||--o{ SERVICE_STANDARD : configures
  APP_USER }o--|| ROLE : assigned
  PARCEL ||--o{ PARCEL_EVENT : records
  PARCEL ||--|| LICENCE_SNAPSHOT : references
  PARCEL ||--o{ NOTIFICATION : triggers
  PARCEL ||--o{ COMPLAINT : receives
  PARCEL }o--|| TARIFF : applies
  CONTACT ||--o{ CONSENT : grants
  CONTACT ||--o{ NOTIFICATION : receives
  PARCEL_EVENT ||--o{ ALERT : may_raise
  ALERT ||--o{ ALERT_ACTION : has

  TENANT {
    uuid id PK
    string name
    string licence_number
    string status
  }
  APP_USER {
    uuid id PK
    uuid tenant_id FK
    uuid role_id FK
    string email
    boolean mfa_enabled
  }
  ROLE {
    uuid id PK
    string name
    json permissions
  }
  PARCEL {
    uuid id PK
    uuid tenant_id FK
    string tracking_code
    string route_from
    string route_to
    string weight_band
    uuid tariff_id FK
    uuid licence_snapshot_id FK
    decimal revenue_balance
    string current_status
  }
  PARCEL_EVENT {
    uuid id PK
    uuid tenant_id FK
    uuid parcel_id FK
    string status
    string idempotency_key
    int device_sequence
    timestamp device_time
    timestamp server_time
  }
  LICENCE_SNAPSHOT {
    uuid id PK
    uuid tenant_id FK
    string licence_status
    string fee_state
    timestamp captured_at
  }
  TARIFF {
    uuid id PK
    string service_type
    string weight_band
    decimal amount
    date effective_from
  }
  SERVICE_STANDARD {
    uuid id PK
    uuid tenant_id FK
    string route
    string service_type
    int commitment_hours
  }
  CONTACT {
    uuid id PK
    string role_in_parcel
    string phone_encrypted
    string email_encrypted
  }
  CONSENT {
    uuid id PK
    uuid contact_id FK
    string channel
    string policy_version
    timestamp granted_at
    timestamp revoked_at
  }
  NOTIFICATION {
    uuid id PK
    uuid parcel_id FK
    uuid contact_id FK
    string channel
    string status
    timestamp sent_at
  }
  COMPLAINT {
    uuid id PK
    uuid parcel_id FK
    string description
    int satisfaction_score
    string evidence_ref
  }
  ALERT {
    uuid id PK
    uuid parcel_event_id FK
    string severity
    string rule_triggered
    string explanation
    string status
  }
  ALERT_ACTION {
    uuid id PK
    uuid alert_id FK
    string actor_type
    string action
    timestamp created_at
  }
  AUDIT_LOG {
    bigint id PK
    string actor
    string action
    string entity
    string prev_hash
    string hash
    timestamp created_at
  }
```

## Notes

- `AUDIT_LOG` is append-only and hash-chained (each row stores the hash of the previous row), so tampering is detectable. It has no foreign keys by design.
- `CONTACT` fields are field-level encrypted; consumers and receivers are not tenants.
- `PARCEL_EVENT` is the source of truth; `PARCEL.current_status` is derived from it.
- `ALERT_ACTION.actor_type` is `ai`, `officer` or `system`, so every AI action and human override is traceable.
