# Architecture

```mermaid
flowchart TD
  A[Gmail Trigger: max 1] --> B[Normalize Email Data]
  B --> C[Classify Customer Email]
  M[GPT-4o mini] -. model .-> C
  P[Structured Output Parser] -. schema .-> C
  C --> D[Prepare Ticket Data]
  D --> E[Check Duplicate Ticket]
  E --> F{Ticket Already Exists?}
  F -->|True| G[Stop: no new ticket]
  F -->|False| H[Restore Ticket Data]
  H --> I[Save Support Ticket]
  I --> J[Route Customer Complaint]
  J -->|shipping / general| K[SupportIQ Response Agent]
  J -->|Other six categories / fallback| L[Ticket retained as analyzed]
  N[GPT-5 mini] -. model .-> K
  O[Knowledge Base: active category] -. read-only tool .-> K
  Q[Orders: ID AND sender email] -. read-only tool .-> K
  K --> R[Update Ticket Response]
  R --> S[Draft ready or pending review]
```

The classifier supports eight categories. Only shipping and general have response-drafting connections in this release. The other categories are stored with status `analyzed`; there is no automated reply, approval or escalation.

The lookup tools use deterministic ticket fields, not model-generated lookup arguments. The knowledge base is a structured Google Sheets lookup, not vector RAG. The workflow is designed for one item per execution.
