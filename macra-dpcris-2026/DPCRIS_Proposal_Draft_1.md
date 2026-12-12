# DPCRIS: Digital Postal and Courier Regulatory Information System

**Proposal for the 2026 Build Digital Innovation Challenge**
Challenge Ref. No.: MACRA/ICT4D/DPCRIS/2026/12/01
Submitted by: [Team name] | Team leader: [Name, email, phone] | Date: [Date, no later than 10 January 2027, 10:00]

> Drafting note (delete before sending): items in [brackets] need your input. Statements marked *(confirm against ToR)* should be checked against the full Terms of Reference at bit.ly/4jpcNKe.

## 1. Executive Summary

[Team name] proposes to build DPCRIS as a single, multi-tenant national platform that gives MACRA real-time visibility of postal and courier operations while giving licensed operators a low-friction way to comply and giving consumers trustworthy parcel tracking.

Our approach rests on four commitments:

1. **End-to-end first.** Before polishing any layer, we get one complete flow working live: offline agent registration, sync, compliance check, notification to sender and receiver, and a regulatory alert on the command-centre dashboard.
2. **Security and privacy by design.** Tenant isolation, role-based access, encryption and tamper-evident audit logs are built into the data layer, not added on top, and are governed by a System Security Plan aligned to the Data Protection Act, 2024 of Malawi.
3. **Explainable, human-overridable AI.** Alerting is rule-based and deterministic. Minor delays trigger automatic traces. Serious violations are escalated to human officers. Every automated action is logged and can be overridden.
4. **Built for Malawian conditions.** Offline-first field capture, low-bandwidth consumer channels (SMS and WhatsApp), and English with Chichewa support.

## 2. Technical Specifications and Framework Architecture

### 2.1 Architecture overview

DPCRIS is delivered across the five operational layers required by MACRA. Each layer maps to one or more of our functional core modules *(confirm the official list of eight modules against the ToR and rename ours to match)*.

| Layer | Components | Proposed technology |
|---|---|---|
| 1. Capture | Agent Android app, QR/barcode generation and scanning, offline event queue | Kotlin (or Flutter), encrypted local database (SQLCipher), WorkManager-style background sync |
| 2. Engine | Multi-tenant core API, compliance processing, service-standards engine | [Node.js/TypeScript or Python/FastAPI], PostgreSQL with row-level security, Redis for queues and rate limiting |
| 3. Bridge | Versioned operator APIs, CSV import pipeline, mock MACRA licensing connector | REST/OpenAPI 3.1, schema-mapping layer, validation service |
| 4. Connect | Notification service, identity-verified AI chatbot, consumer apps | Flutter or React Native (Android and iOS), SMS/WhatsApp/email gateway adapters, LLM behind a verification gate |
| 5. Response | Command-centre web dashboard, explainable alerting, officer mobile app | React/TypeScript, streaming updates over WebSockets or SSE |

### 2.2 Proposed functional core modules

1. Identity and Access Management (users, roles, MFA, tenants)
2. Parcel Registry and Tracking (unified DPCRIS parcel record, lifecycle events)
3. Offline Sync Service (idempotent ingestion, conflict handling)
4. Compliance and Tariff Engine (licence checks, tariff verification, revenue assurance)
5. Service Standards Engine (code-free delivery-time commitments by route and service type)
6. Integration Gateway (versioned APIs, CSV ingestion, schema mapping, MACRA licensing sync)
7. Notification and Consent Service (multi-channel alerts, consent logging)
8. Oversight, Alerting and Audit (dashboard KPIs, AI guardrails, immutable audit log)

### 2.3 Minimum Parcel Data Set

Each parcel record contains: system-generated ID; route details; weight band; applied tariff; sender and receiver contacts; licensing snapshot (licence status and fee state at time of registration); revenue balances; and notification tracking history. Lifecycle statuses: registered, dispatched, in transit, arrived, collected. Each status change is an immutable event.

### 2.4 Mock environment for the demonstration

To demonstrate all five layers without live dependencies, we will provide: three simulated courier operators with distinct data formats; a mock MACRA licensing service returning valid, expired and suspended statuses; simulated SMS/WhatsApp/email gateways with an inspectable outbox; and a seed dataset covering normal, delayed and violating parcels.

## 3. Security and Privacy Engineered by Design

A System Security Plan (SSP) will be written first and used as the reference for the build, then delivered as a final verified document.

### 3.1 Data Protection Act 2024 compliance

- **Data minimisation:** only fields in the Minimum Parcel Data Set are collected. Receiver contact data is visible only to the sender, the handling operator and authorised MACRA roles.
- **Explicit consent logging:** consent for notifications is captured at registration (agent app and consumer app), timestamped, versioned and revocable. No notification is sent without a valid consent record.
- **Identity verification:** personal parcel records are shown only after OTP or equivalent verification, in the app and in the chatbot.
- **Retention and anonymisation:** automated retention schedules. After the retention period, personal fields are irreversibly anonymised while aggregate statistics are preserved. *(Confirm retention periods against the Act and the ToR.)*

### 3.2 Infrastructure security

| Control | Design |
|---|---|
| Tenant isolation | Tenant ID on every row, enforced by PostgreSQL row-level security and tested with automated cross-tenant access tests |
| RBAC | Roles for agent, operator admin, MACRA officer, MACRA analyst, auditor and consumer. Permissions enforced at the API on every endpoint |
| MFA | Mandatory for all MACRA officers and operator administrators (TOTP or equivalent) |
| Encryption in transit | TLS 1.3, certificate pinning in mobile apps |
| Encryption at rest | Database and backup encryption. Field-level encryption for contact details. Encrypted local storage on devices |
| Rate limiting | Per-user, per-tenant and per-IP limits, stricter on authentication and chatbot endpoints |
| Audit logging | Append-only, hash-chained log of logins, data changes and AI actions. Periodic integrity verification |
| Secrets | No credentials in code or repositories. Secrets in a managed vault or environment-injected store |

### 3.3 Security assurance

- Threat model (STRIDE-based) per layer, with data-flow maps
- Dependency and secret scanning in CI
- Automated tenant-isolation and authorisation test suites
- Readiness for MACRA's independent assessment: we commit to remediating all high-risk findings within the designated timeframe

## 4. API Integration Approach for External Operator Systems

1. **Versioned REST APIs** (`/v1/...`) documented in OpenAPI 3.1, with sandbox keys, sample payloads and an onboarding kit.
2. **Validated CSV import** for operators without APIs: template downloads, row-level validation, error reports and re-upload without duplication.
3. **Schema mapping layer:** each operator's source format is mapped declaratively to the unified DPCRIS schema. New operators are onboarded by configuration, not code changes.
4. **Idempotency and reconciliation:** every inbound event carries an idempotency key. Duplicate deliveries are safe and a reconciliation report highlights gaps.
5. **MACRA Licensing Sync:** a connector interface with a mock implementation that fetches licence status (valid, expired, suspended) and attaches it to operator credentials without duplicating records. The real system can replace the mock by swapping the adapter.
6. **Operator credentials:** per-tenant API credentials with rotation, scope limits and revocation.

## 5. Design Methodology: Tracking Module and Event-Driven AI Notification Engine

### 5.1 Tracking module

- Each parcel gets a system-generated ID and a QR/barcode label produced on-device.
- Lifecycle changes are recorded as events (event sourcing). Current status is derived from the event stream.
- **Offline-first:** events are written to an encrypted local queue with idempotency keys, and a background sync service uploads them with retry and exponential backoff when connectivity returns. The server rejects duplicates and orders events by device timestamp and sequence number.
- Conflicts (for example an out-of-order scan) are resolved by explicit rules and flagged for review rather than silently overwritten.

### 5.2 Event-driven notification engine

1. Every status event is published to an internal event bus.
2. The notification service checks consent, selects the channel (SMS, WhatsApp or email) and sends to both sender and receiver on arrival and collection.
3. Delivery results are stored and retried with fallback channels.

### 5.3 Explainable AI guardrails

| Condition | Automated action | Human involvement |
|---|---|---|
| Minor delay (configurable threshold) | Automatic trace and operator warning | None required, logged |
| Repeated or significant delay | Raised to at-risk status and operator escalation | Officer notified |
| Serious violation (for example unlicensed operator, tariff manipulation, suspected revenue leakage) | No automatic penalty | Escalation to a human officer by email and independent mobile app |

Every alert stores the rule or model signals that triggered it, the inputs, and a plain-language explanation. Officers can override or dismiss any AI action, and the override is logged. The chatbot only answers tracking queries after identity verification, supports English (and Chichewa as a stretch goal), and cannot take regulatory actions.

## 6. User Experience Approach

- **Agent app:** large touch targets, minimal fields, clear offline and sync indicators, plain-language quick-start guide inside the app.
- **Consumer apps:** track by QR or ID, consent management, complaint submission with evidence upload, satisfaction scoring.
- **Command centre:** KPI cards, operator trends, violation tracking and complaint evidence exports, designed for non-technical officers.

## 7. Delivery Plan and Deliverables

| Weeks | Focus |
|---|---|
| Proposal phase (to 10 Jan 2027) | Architecture, SSP outline, mock data design, consent letters, proposal submission |
| Build phase, early | Data model, tenant isolation, offline sync, agent app, core API |
| Build phase, mid | Bridge layer, compliance engine, notifications, consumer apps |
| Build phase, late | Dashboard, AI guardrails, hardening, documentation, SSP verification |
| Grand Final | Live demonstration, source code, handover pack |

We will deliver everything listed in Section 6 of the call: working end-to-end system, source code with deployment instructions, engineering documentation (architecture, uniform data schema, OpenAPI kit), final SSP, operator materials, and a handover framework with a requirements traceability matrix and running-cost projections.

## 8. IP, Handover and Sustainability

We accept the IP assignment and licensing terms in Section 8 of the call. We will document pre-existing components and open-source licences, provide a schedule of running costs, dependencies and cloud licences, and support remediation of independent assessment findings.

## 9. Team

| Member | Role | Relevant experience |
|---|---|---|
| [Name] (Team Leader) | [Android / offline-first lead] | [Experience] |
| [Name] | [Backend and architecture lead] | [Experience] |
| [Name] | [Security and data protection lead] | [Experience] |
| [Name] | [Dashboard and AI/alerting engineer] | [Experience] |
| [Name] | [UX, product and documentation] | [Experience] |

All members are Malawian citizens or residents aged 18 or above. None of us is involved in organising, managing, mentoring or judging the challenge, nor is an immediate family member of such a person.

## 10. Declaration and Consent

We confirm that we have read and accept the Challenge Terms and Conditions and Terms of Reference. Individual signed consent from every team member, including the team leader, is attached as Annexes A1 to A5.

**Annex template, individual consent:**
I, [full name], a member of team [team name], confirm that I have read and accept the Terms and Conditions and Terms of Reference of the 2026 Build Digital Innovation Challenge (Ref. MACRA/ICT4D/DPCRIS/2026/12/01) and consent to this proposal being submitted on my behalf.
Signature: __________ Date: __________ National ID/ Residency document no.: __________
