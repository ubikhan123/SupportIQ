# SupportIQ | AI-powered customer support triage

**Version 1.0 · Portfolio MVP · Draft-only · Self-hosted n8n**

SupportIQ is an agentic email-support workflow for a fictional fashion store, NovaWear. It classifies incoming support requests, creates traceable tickets, retrieves company policies and matching order records, and saves grounded customer response drafts for review.

## Highlights

- Gmail polling with a dedicated `SUPPORTIQ` subject filter.
- Eight-category classification, intent extraction, priority, sentiment and human-review flag with structured JSON output.
- Sequential duplicate-ticket detection using the Gmail message ID.
- Read-only knowledge base and order lookup tools with deterministic filters.
- Response drafting for **shipping and general inquiries**; the remaining six categories are classified and stored only.
- Existing ticket updates with `draft_ready` or `pending_review` status.
- Basic retries for AI nodes; no automatic sending or order mutations.

## Architecture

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

## Technology stack

| Layer | Technology |
|---|---|
| Orchestration | n8n (original export: self-hosted 2.48.7) |
| Runtime | Docker |
| Inbox | Gmail API / OAuth2 |
| Classification | OpenAI GPT-4o mini + Structured Output Parser |
| Draft generation | OpenAI GPT-5 mini + tool calling |
| Storage | Google Sheets |

## Quick start

1. Start a local n8n instance and create a Google spreadsheet with the three supplied CSV tabs.
2. Import `workflows/supportiq.json` into n8n.
3. Connect your own Gmail, Google Sheets and OpenAI credentials. Replace the spreadsheet placeholder and reselect the relevant tab in each Sheets node.
4. Confirm the trigger is limited to one email and keep the workflow inactive during manual testing.
5. Set the synthetic authorized order's email to your own test sender **in your private sheet only**. Send a message containing `SUPPORTIQ` in the subject and run the test workflow.
6. Verify the draft and ticket status in the private sheet. No automatic reply is sent.

See the [setup guide](docs/setup-guide.md) for precise node configuration and the [test plan](tests/test-cases.md) for test cases and observed results.

## Validation and release scope

The development workflow was manually exercised with general inquiries, a matching order, invalid and unauthorized orders, prompt injection, duplicate detection and response updates. Final reported examples returned correct business hours, delayed order details, and a pending-review draft without exposing the other customer's order. These are development observations, not an automated test suite or security certification. The sanitized release copy has been statically checked but must be imported and retested using new credentials.

## Security and limitations

- Intended for synthetic data and a single email per execution; `.first()` references are not batch-safe. The trigger maximum is set to one in this release copy. Do not feed batches or run overlapping tests.
- Sender address matching is a basic lookup restriction, not strong identity authentication. AI behavior is not a security boundary.
- Duplicate detection is a sequential read-before-append check, not an atomic unique constraint. Failed drafts may require manual recovery.
- `pending_review` is a stored status, not a human approval system. Some model drafts may suggest unsupported verification options or actions; review manually.
- Google OAuth testing refresh tokens may expire. API usage is billed separately. Model outputs and service availability may vary.
- No production deployment, auto-reply, vector RAG or full dashboard is implemented.

See [security notes](docs/security.md) and [roadmap](docs/roadmap.md).

## Repository contents

| Path | Purpose |
|---|---|
| `workflows/` | Sanitized importable workflow template |
| `database/` | Synthetic CSV fixtures, no customer records from the original sheet |
| `prompts/` | Classifier and response prompts + schema |
| `docs/` | Architecture, configuration, security, roadmap and portfolio copy |
| `tests/` | Manual test matrix and static checks |

## License

No open-source license has been selected yet. The repository owner should choose one before granting reuse rights.
