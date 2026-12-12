# 05. Explainable AI Guardrails and Escalation

Minor delays are handled automatically. Serious violations always go to a human. Every step is logged and overridable.

```mermaid
flowchart TD
  EV["Status event or scheduled check"] --> RULES["Rules Engine (configurable thresholds)"]
  RULES --> Q{"Severity?"}

  Q -- "None" --> OK["No action"]

  Q -- "Minor delay" --> T1["Automatic trace on parcel"]
  T1 --> W1["Warn operator"]
  W1 --> LOG

  Q -- "Repeated or significant delay" --> T2["Mark parcel at-risk"]
  T2 --> W2["Escalate to operator and notify MACRA officer"]
  W2 --> LOG

  Q -- "Serious violation" --> H1["No automatic penalty"]
  H1 --> H2["Escalate to human officer (email and independent mobile app)"]
  H2 --> REV{"Officer decision"}
  REV -- "Confirm" --> ACT["Officer-initiated regulatory action"]
  REV -- "Dismiss or override" --> OVR["Override recorded with reason"]
  ACT --> LOG
  OVR --> LOG

  LOG[("Audit Log: rule triggered, inputs, explanation, actor (ai / officer / system)")]
  LOG --> DASH["Dashboard: explanation visible to officers"]
```

## Chatbot gate

```mermaid
flowchart LR
  U["Consumer asks about a parcel"] --> V{"Identity verified (OTP)?"}
  V -- "No" --> OTP["Request verification"]
  OTP --> V
  V -- "Yes" --> SCOPE{"Parcel linked to this identity?"}
  SCOPE -- "No" --> DENY["Refuse and log"]
  SCOPE -- "Yes" --> LLM["LLM answers from tracking data only"]
  LLM --> LOGC[("Log interaction")]
```

## Notes

- Escalation logic is **deterministic and rule-based**, so it can be explained and tested. Use an LLM only for the chatbot's language interface.
- The chatbot has read-only access to the verified user's own parcels and cannot trigger regulatory actions.
