# n8n Workflow Demos

Three small, importable n8n workflows by Muhammad Hassan Raza. They show how I build automation: a clear trigger, one job per step, placeholder endpoints you replace with your own, and a failure path so nothing fails silently.

No real credentials, phone numbers or client URLs are in these files. Every endpoint is an example.com placeholder.

## The workflows

| File | What it does | Trigger |
| --- | --- | --- |
| [lead-follow-up-reminder.json](lead-follow-up-reminder.json) | Waits one hour after a new lead, then sends a polite reminder only if the lead has not replied | Webhook |
| [missed-call-alert.json](missed-call-alert.json) | Turns a missed-call event into a clear callback alert and posts it to a sheet or team webhook | Webhook |
| [daily-ticket-summary.json](daily-ticket-summary.json) | Every morning at 8am, fetches open tickets and posts a short summary to the team | Schedule |

## How to import

1. Open your n8n instance and choose Workflows, then Import from File.
2. Pick one JSON file from this folder.
3. Replace every example.com placeholder URL with your own webhook, sheet endpoint or API.
4. Add your own credentials inside n8n. Never paste credentials into the workflow JSON itself.
5. Run once with the sample input below, read the execution log, then activate.

## Sample input and output

Lead follow-up reminder, webhook body:

```json
{"name": "Test Lead", "phone": "+10000000000", "replied": false}
```

Expected result: after the wait step, the reminder request is sent to your placeholder endpoint with the lead name inside the message. Send the same body with `"replied": true` and the workflow logs instead of messaging. That branch is the point: never chase a person who already answered.

Missed call alert, webhook body:

```json
{"caller": "+10000000000", "time": "09:42"}
```

Expected result: one alert line, "Missed call from +10000000000 at 09:42. Call back within 15 minutes.", posted to your sheet or team webhook.

Daily ticket summary: no input needed. Point the fetch step at your ticket system API. Expected output is one short summary message with the open count and the oldest ticket, so the team starts the day knowing where the risk is.

## Failure handling

- A silent failure costs more than a loud one. In production I add an error workflow in n8n settings so any failed execution sends an alert with the workflow name and the failing node.
- HTTP steps should retry once or twice on a timeout, then alert. Endless retries hide real outages.
- Test the unhappy path before activating: wrong number, empty response, API down. If the workflow cannot explain what went wrong, it is not finished.
- Keep credentials in n8n credential storage, never in node fields, code or Git.

## Full GoHighLevel systems

These demos are simple public examples. My complete GoHighLevel snapshot systems for 13 service niches are on Gumroad: https://ghlsnapshotworks.gumroad.com

All links: https://linktr.ee/ghlsnapshotworks
