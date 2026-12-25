# Café Operations & Inventory Automation

**Category:** Business automation  
**Validation status:** Limited real-world pilot

Scheduled stock checks, recipe-based cost reporting and operational alerts for a café.

## Business problem

Manual inventory checks and informal replenishment coordination can make it hard for small cafés to spot shortages and review recipe costs consistently.

## My contribution

I built scheduled monitoring and notification workflows for stock levels, recipe usage and operational reporting, incorporating rules to limit repeated alerts.

## Implementation overview

The automation reads inventory and recipe records, filters low-stock and priority conditions, sends appropriate notifications, logs alerts and prepares weekly profitability summaries.

### Conceptual workflow

```text
Schedule -> Read inventory / recipes -> Apply conditions -> Notify & log
```

This summarizes intended workflow behavior; it is not a literal export.

### Technical decisions

- Daily stock and priority checks
- Recipe and cost summaries, including weekly profitability reporting
- Cooldowns and alert limits to reduce unnecessary repetition
- Notification logs and webhook-based replenishment requests

## Evidence and validation

A limited three-day café pilot was reported, with positive initial feedback from the manager. The archived workflow shows stock, profitability and priority alert branches.

- Original n8n canvas with low-stock checks, weekly profitability reporting and priority alerts. The visible warning is retained as captured. (reviewed archived capture; binary withheld pending publication review).

## Limitations

The pilot was not a long-term evaluation. Savings, profitability improvements and reliability were not formally measured. A warning on one node is visible in the original capture.

## Technologies

n8n, Google Sheets, WhatsApp, Webhooks.

## Repository scope

Documentation only. No runnable workflow export or source code is included.
