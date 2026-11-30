# Security notes

## Implemented boundaries

- Read-only agent tools; no email-sending or transaction nodes.
- Order lookup is constrained by order ID AND original sender email taken from workflow data.
- Active-policy filter and structured classification schema.
- Prompt instructions reject role changes, disclosure requests and sensitive data collection.
- Duplicate ticket check and human review status.

## Known limitations

This is a demo, not a production security boundary. Email sender matching is not verified identity; spoofing/account compromise are outside the tested scope. The model may suggest incorrect verification wording even after prompt hardening. The `.first()` references can mix data if a batch is passed; keep one item per execution and do not process overlapping runs. Sheets read-before-append is non-atomic. Human review is just a status field. Logs may contain customer messages and tool results; restrict execution access and retention before using any real data. Do not use real orders or send generated drafts without manual review.

## Public-export changes

- Removed credential binding objects, private spreadsheet ID and cached URLs, original workflow ID/version ID and instance metadata.
- Changed Gmail trigger max results from 5 to 1 to match the single-item MVP design.
- Disabled agent intermediate-step output by default to reduce unnecessary exposure; available for controlled debugging.
- Replaced spreadsheet resource locators with an ID placeholder and tab names. The importer must reconnect and reselect resources.
- Retained original prompts, node names, connections and operation mappings. Export remains inactive; no live deployment was performed.

The public export has passed static checks only. Run the manual tests with fresh credentials before claiming release validation.
