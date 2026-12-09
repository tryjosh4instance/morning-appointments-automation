# Morning Appointments Automation

A multi-workflow n8n project that automates appointment validation, reminder delivery, team scheduling digests, execution-error notifications, and daily operational reporting.

## Business problem

Appointment operations often involve repetitive data checks, manual reminder emails, individual schedule updates, and reactive error handling. This creates avoidable administrative work and makes it harder to see which appointments were processed, which notifications were delivered, and where failures occurred.

This project demonstrates a modular workflow-based approach using n8n, Google Sheets, and Gmail.

## Architecture

The repository contains five n8n workflow exports:

| Export | Purpose |
|---|---|
| `01-appointment-processor.json` | Reads appointment rows, validates required fields and formats, checks duplicate appointment IDs, routes valid records into the notification queue, updates processing status, and logs processing outcomes. |
| `02-notification-sender.json` | Retrieves pending and retry-scheduled notifications, sends reminder emails, updates delivery status, and schedules retries. It marks exhausted records after the configured retry limit. |
| `03-team-morning-digest.json` | Runs on a schedule, groups eligible appointments by assigned team member, sends each team member a consolidated morning digest, and logs delivery outcomes. |
| `04-error-monitoring-escalation.json` | Uses n8n's Error Trigger to capture workflow execution failures, write an incident record to the execution log, and send an alert email. |
| `daily-execution-summary.json` | Aggregates appointment, notification, digest, and workflow execution metrics into a daily summary record for the reporting sheet/dashboard. |

## Technology choices

- **n8n:** Visual workflow orchestration, integrations, conditional routing, JavaScript-based data transformation, scheduled execution, and error handling.
- **Google Sheets:** Lightweight, accessible data store for appointment records, notification queue, configuration, digest logs, execution logs, and daily summaries. It also makes test data and operational results easy to inspect.
- **Gmail:** Uses a familiar communication channel for appointment reminders, team digests, and operational alerts.

This stack was selected for a practical low-code prototype that can be demonstrated and maintained without first building a custom application backend.

## Setup

### 1. Requirements

- A running n8n instance.
- A Google account with access to the Google Sheets document you create.
- A Gmail account connected to n8n through OAuth2.
- A Google Sheets workbook with the tabs and column headers used by the workflows.

### 2. Prepare Google Sheets

Create a workbook and recreate the sheets referenced by the workflows. At minimum, the project uses:

- `Appointments`
- `Notification_Queue`
- `Configuration`
- `Digest_Log`
- `Execution_Logs`
- `Daily Summary Log`

The `Appointments` sheet should contain the appointment fields referenced by the workflow, including appointment ID, client name/email, appointment date/time, service, assigned team member/email, status, location, processing status, processed timestamp, and validation error.

The notification queue should include notification ID, appointment ID, recipient email, notification type, subject, message, status, attempts, retry timestamps, sent timestamp, and error message. The configuration sheet supplies retry intervals, maximum retries, and notification enablement settings.

Use the node mappings in the JSON exports as the source of truth for additional column names and field mappings.

### 3. Import and reconnect

1. Import each JSON file into n8n.
2. Open every Google Sheets node and select your own workbook and the correct sheet tab. The exported files intentionally use `YOUR_GOOGLE_SHEET_ID` instead of the original private workbook ID.
3. Reconnect your Google Sheets OAuth2 credential to each Google Sheets node.
4. Reconnect your Gmail OAuth2 credential to each Gmail node.
5. In Workflow 4, replace `YOUR_ALERT_EMAIL` with the address that should receive workflow failure alerts.
6. Review schedule trigger times and the timezone configured on your n8n instance.
7. Save and test each workflow with non-production sample records before enabling schedules.

### 4. Configure the Error Workflow

After importing Workflow 4, set it as the Error Workflow in the settings of the workflows whose unhandled execution failures it should capture. The Error Trigger workflow does not automatically monitor other workflows merely by existing.

The notification and digest workflows also contain handled-error branches. Those branches should be tested independently because errors routed through a node's continue-on-error output may not become unhandled workflow failures for the Error Trigger.

## Retry behavior

The notification dispatcher is designed around configurable retry intervals (the project test configuration used 5, 15, and 30 minutes) and a maximum retry count. Pending and retry-scheduled records are eligible for dispatch when their retry time is due. Exhausted records are marked as `max_retries_reached` rather than being continuously picked up.

Review the `Configuration` sheet and the expressions in the dispatcher before using the workflow in a live environment.

## Testing performed in the project

The development walkthrough covered:
- Appointment validation and rejection of invalid records.
- Creating notification jobs for eligible appointments.
- Successful reminder email delivery and status update.
- Retry scheduling and maximum-retry handling.
- Team digest generation and logging.
- Daily summary aggregation.
- Error monitoring workflow structure and alert configuration.

These are prototype-level tests using sample spreadsheet data and connected Gmail/Google Sheets accounts. Results may differ after importing into another n8n instance or changing the sheet schema.

## Security notes

The repository exports are sanitized for sharing:
- Removed n8n credential references and credential IDs.
- Replaced the original Google Sheets document ID with `YOUR_GOOGLE_SHEET_ID`.
- Removed cached Google Sheets URLs and node webhook IDs.
- Replaced the personal alert recipient with `YOUR_ALERT_EMAIL`.
- Removed instance-specific workflow metadata.
- Kept workflow node logic, expressions, and connections.

You must reconnect credentials and configure your own spreadsheet and alert email after import. Never commit OAuth tokens, API keys, passwords, private customer data, or production spreadsheet exports.

## Suggested improvements

- Move operational data from Google Sheets to PostgreSQL or another transactional database as volume and concurrency increase.
- Add stronger idempotency controls and unique constraints for notification jobs.
- Separate transient delivery errors from permanent errors and avoid retrying permanent failures.
- Add alert escalation policies, ownership, and resolution tracking for incidents.
- Add automated tests for date/time edge cases, duplicate records, retry timing, and malformed inputs.
- Add a role-protected web dashboard and historical trend reporting.
- Integrate calendar systems and SMS or other notification channels.
- Add deployment/versioning practices for n8n workflows and environment-specific configuration.

## Repository structure

```text
morning-appointments-automation/
├── README.md
└── workflows/
    ├── 01-appointment-processor.json
    ├── 02-notification-sender.json
    ├── 03-team-morning-digest.json
    ├── 04-error-monitoring-escalation.json
    └── daily-execution-summary.json
```
