# Nudge Automation

**Category:** Workflow automation  
**Validation status:** Tested prototype

Rule-based lead capture and timed reminders with opt-out and duplicate prevention.

## Business problem

High-intent customer interactions may not lead to a completed next step. Manual follow-up can be inconsistent, while excessive automated messages risk frustrating customers.

## My contribution

I created and tested a two-workflow lead processing and reminder system, then corrected duplicate records and repeated notification behavior.

## Implementation overview

Incoming events are normalized and evaluated for intent. Lead state is tracked in a sheet, and scheduled reminders are subject to timing and eligibility controls.

### Conceptual workflow

```text
Incoming event -> Normalize & score -> Upsert lead -> Wait & check -> Eligible reminder
```

This summarizes intended workflow behavior; it is not a literal export.

### Technical decisions

- Webhook ingestion and normalized lead records
- Rule-based intent scoring and upsert logic
- Three-hour wait and 12-hour cooldown
- Daily cap of one reminder and opt-out handling

## Evidence and validation

Workflow testing identified duplicate processing and repeated reminders; these behaviors were corrected.

No screenshot was supplied; this page describes reported prototype testing.

## Limitations

No commercial deployment or measured conversion improvement is established. A workflow screenshot was not supplied, so the diagram is a conceptual summary rather than execution evidence.

## Technologies

n8n, Google Sheets, Webhooks, Conditional logic.

## Repository scope

Documentation only. No runnable workflow export or source code is included.
