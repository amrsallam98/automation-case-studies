# Nawaf AI

**Category:** Conversational AI  
**Validation status:** Prototype / market validation

Arabic lead qualification and broker handoff for real-estate inquiries.

## Business problem

Real-estate brokers spend time gathering requirements and replying to repetitive inquiries before they can identify prospects needing their attention.

## My contribution

I defined the target segment, designed the conversation and developed session checks, intent routing, lead capture and notification logic.

## Implementation overview

The prototype gathers property requirements in Arabic, maintains session context, structures lead information and routes qualified inquiries to a broker.

### Conceptual workflow

```text
Inquiry -> Check session -> LLM routing -> Collect requirements -> Broker handoff
```

This summarizes intended workflow behavior; it is not a literal export.

### Technical decisions

- Session checks and LLM-based routing
- Structured requirement collection and lead capture
- Configured human-agent notification and lead-save branch
- WhatsApp integration and customer replies

## Evidence and validation

An archived n8n workflow shows the highlighted customer-reply route and a configured lead-save branch. Preparation included a potential pilot with a Saudi broker specializing in warehouses.

- Archived n8n workflow showing session checks, agent routing, the highlighted reply path and configured lead-save branch. (reviewed archived capture; binary withheld pending publication review).
- [nawaf-site.jpg](evidence/nawaf-site.jpg): Arabic landing page and illustrative customer conversation.

## Limitations

No completed client deployment, executed lead-save branch or commercial result has been confirmed.

## Technologies

n8n, LLM APIs, WhatsApp, Webhooks, Structured data.

## Repository scope

Documentation only. No runnable workflow export or source code is included.
