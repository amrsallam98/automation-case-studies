# Leen AI

**Category:** Conversational AI  
**Validation status:** Functional prototype

An AI-powered appointment booking workflow designed for Saudi dental clinics.

## Business problem

Reception teams juggle appointment requests and repetitive questions alongside daily responsibilities. Delayed replies and scheduling conflicts can create friction for customers.

## My contribution

I designed and developed a conversational automation prototype for WhatsApp reception, translating appointment intent into structured booking actions.

## Implementation overview

The workflow maintains session state, identifies the doctor or service, resolves available slots, stores booking records and sends a customer reply. Alternative scheduling and conflict-handling branches were configured.

### Conceptual workflow

```text
Incoming message -> Intent & session -> Resolve slot -> Save booking -> Customer reply
```

This summarizes intended workflow behavior; it is not a literal export.

### Technical decisions

- Intent routing and session updates
- Doctor and service-slot resolution
- API calls to save a booking and reserve a service slot
- Customer replies and configured alternatives for booking conflicts

## Evidence and validation

A captured n8n execution is marked Succeeded. The highlighted route shows session updates, booking steps and a customer reply.

- Captured n8n execution: the highlighted green route shows a successful tested booking path. Grey branches are configured alternatives. (reviewed archived capture; binary withheld pending publication review).

## Limitations

This verifies one booking path, not all branches. The prototype was not commercially deployed with a paying client, and no business impact has been measured.

## Technologies

n8n, LLM APIs, Webhooks, Session management.

## Repository scope

Documentation only. No runnable workflow export or source code is included.
