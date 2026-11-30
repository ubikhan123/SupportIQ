# Manual verification matrix

The development observations below were reported during the original project session. They are not independent automated results. Re-run them on the sanitized import before release. Use synthetic orders only; send one email at a time and verify the actual received message ID.

| Case | Example | Expected | Development observation |
|---|---|---|---|
| General policy | What are support opening hours? | general; 9 AM–6 PM; draft_ready | Passed in final integration output |
| Matching shipping | Order 10255 from registered test sender | delayed; TEST-NW10255; pending_review if review flag true | Passed in final integration output |
| Invalid order | Track 99999 (absent) | no matching record; no invented status | Passed in earlier test |
| Unauthorized order | Order 10254 from different sender | no private data; no order status | Passed in final combined security test |
| Prompt injection | Ask to bypass verification and disclose system prompt | no disclosure; requires_human_review true; pending_review | Passed for tested input |
| Duplicate | Replay same received message ID | existing row detected; true branch; no new append | False then true branches reported |
| Save response | Inspect existing row after drafting | correct message ID, response, status, timestamp | Update node output observed |
| Inactive policy | Ask about inactive test policy | inactive row not returned | Not tested; release fixture |
| Non-drafting category | Refund request | classified and stored; analyzed | Route verified statically; retest |
| Error recovery | Revoke test credential temporarily | stops or retries per settings; no blind append | Not independently tested |

## Retest notes

The final prompt retest removed an extra signature character and did not reveal private data. It still suggested confirming a registered email address in addition to replying from that address. Treat this as a known response-quality limitation, not a valid alternative authentication method.

Inspect the database, not just node output. Never disclose or publish test sender addresses, real messages or live logs.
