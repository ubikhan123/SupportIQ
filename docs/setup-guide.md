# Local installation and setup

## 1. Start n8n

Use an existing n8n instance if available. For a fresh local Docker installation:

```bash
docker volume create supportiq_n8n
docker run -d --name supportiq-n8n --restart unless-stopped \
  -p 127.0.0.1:5678:5678 -v supportiq_n8n:/home/node/.n8n \
  -e N8N_HOST=localhost -e N8N_PROTOCOL=http -e N8N_PORT=5678 \
  docker.n8n.io/n8nio/n8n:2.48.7
```

Open `http://localhost:5678`. The original project used n8n 2.48.7; check the image tag is available before installation, or use a compatible version. Do not start a second container on an occupied port.

## 2. Prepare Google Sheets

Create a private spreadsheet named `SupportIQ_Database` with tabs `Orders`, `Knowledge_Base`, `Support_Tickets`. Import the matching CSV files into each tab, preserving header names. The Support_Tickets fixture contains headers only. Keep the `is_active` field compatible with the lookup value `true`; verify how Sheets imports booleans. Dates and amounts in the fixtures are fictional.

## 3. Credentials

In Google Cloud Console, enable Gmail API and Google Sheets API (and Google Drive API if required for spreadsheet listing). Configure your own OAuth consent screen and OAuth web client. Add the exact OAuth redirect URL shown by n8n (usually `http://localhost:5678/rest/oauth2-credential/callback`); use the same host when opening n8n. If the OAuth app is in Testing, add the test account and expect periodic reauthorization. Create your own OpenAI API key with model access and billing enabled. Store credentials in n8n, not in this repository.

## 4. Import and reconnect

Import `workflows/supportiq.json` via the n8n workflow menu. It is inactive and contains no credential bindings. Reconnect these nodes:

| Node | Credential / selection |
|---|---|
| Gmail Trigger | Gmail OAuth2; Max Results = 1 |
| OpenAI Chat Model | OpenAI API; GPT-4o mini |
| OpenAI Chat Model1 | OpenAI API; GPT-5 mini |
| Save Support Ticket | Google Sheets OAuth2; Support_Tickets; Append |
| Check Duplicate Ticket | Google Sheets OAuth2; Support_Tickets; Get Row(s) |
| Knowledge_Base_Lookup | Google Sheets OAuth2; Knowledge_Base; Get Row(s) |
| Order_Lookup | Google Sheets OAuth2; Orders; Get Row(s) |
| Update Ticket Response | Google Sheets OAuth2; Support_Tickets; Update Row |

For **each of the five Sheets nodes**, replace `REPLACE_WITH_YOUR_SPREADSHEET_ID` by selecting your own spreadsheet and the intended tab from the UI; reselect columns if prompted. Do not use any original database ID.

## 5. Confirm key settings

- Check Duplicate Ticket: filter `message_id`; Always Output Data ON; first match only.
- Ticket Already Exists: nonempty message ID → true (stop); false → Restore Ticket Data → Save Support Ticket.
- Knowledge_Base_Lookup: category from Prepare Ticket Data; `is_active` fixed `true`; combine AND; all matching rows.
- Order_Lookup: order ID and original sender email from Prepare Ticket Data; combine AND; first matching row.
- Update Ticket Response: match `message_id`; update only response, status, timestamp and matching ID.
- Both AI roots: retry on fail; two-second wait. Database append: no automatic retry.
- Response Agent intermediate steps are off in the public copy; turn on temporarily for synthetic debugging only.

## 6. Run the demonstration

In your private Orders sheet, change the synthetic Alex Demo email to the actual test sender email; do not commit that email. Send one test message at a time from the test sender to the connected inbox. Use subject `SUPPORTIQ - ...`. Fetch the new event and execute the workflow once; verify the new message ID and ticket row. Replay the same input to test duplicate prevention. Keep automatic sending disabled (there is no send node). Follow `tests/test-cases.md`.

## Troubleshooting

- Gmail OAuth unauthorized: check session and exact callback host, reconnect credentials.
- API 401: replace expired or revoked key in n8n. API credits and ChatGPT subscriptions are separate.
- Parser empty response: verify classifier prompt/schema wrapper, model and token budget (4096 in export).
- Empty policy lookup: check category and boolean formatting; the tested fixed value is lowercase `true`.
- Empty order lookup: check the exact order ID and original sender email, never remove the email filter to make a positive test pass.
- Ticket saved but drafting failed: inspect the failed execution and recover the existing ticket manually rather than blindly appending a new row.
