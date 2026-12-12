# 02. End-to-End Flow: Offline Registration to Regulatory Alert

This is the flow to get working first. It covers offline registration, sync, compliance check, notification and dashboard alerting.

```mermaid
sequenceDiagram
  autonumber
  actor Agent as Field Agent
  participant App as Agent App
  participant LDB as Local Encrypted DB
  participant Sync as Sync Service
  participant API as Core API
  participant DB as PostgreSQL (RLS)
  participant Comp as Compliance Engine
  participant Bus as Event Bus
  participant Notif as Notification Service
  participant Msg as SMS / WhatsApp / Email
  participant Dash as Command Centre

  Note over Agent,LDB: No internet connection
  Agent->>App: Register parcel, capture consent
  App->>LDB: Store event with idempotency key and sequence number
  App-->>Agent: QR label generated on-device

  Note over Sync,API: Connectivity returns
  Sync->>LDB: Read pending events
  Sync->>API: POST events (TLS, token, idempotency key)
  API->>API: Authenticate, resolve tenant, rate-limit
  API->>DB: Insert events (duplicates rejected)
  API->>Comp: Check licence snapshot and tariff
  Comp-->>API: Result (compliant / flagged)
  API->>Bus: Publish ParcelRegistered
  API-->>Sync: Acknowledge accepted event IDs
  Sync->>LDB: Mark events as synced

  Bus->>Notif: ParcelRegistered
  Notif->>Notif: Verify consent record
  Notif->>Msg: Send to sender and receiver
  Msg-->>Notif: Delivery result
  Notif->>DB: Store delivery status

  Bus->>Dash: Flagged compliance event
  Dash-->>Dash: Raise alert for officer review
```

## Notes

- **Idempotency key:** the same event can be sent many times without creating duplicates.
- **Sequence number:** lets the server detect out-of-order scans and flag them for review instead of silently overwriting.
- **Retry:** failed syncs retry with exponential backoff; events stay queued until acknowledged.
