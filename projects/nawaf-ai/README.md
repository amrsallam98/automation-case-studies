# Nawaf AI | Arabic Real Estate Lead Qualification

**Built by:** Amr Sallam  
**Status:** Functional prototype with locally validated demonstration; not a confirmed commercial deployment.  
**Stack:** n8n, JavaScript, OpenAI API, structured JSON; original prototype designed for WhatsApp, webhooks and session storage.

## Business problem

Real-estate brokers spend time answering repetitive questions and gathering customer requirements before deciding which inquiries need their attention.

## My contribution

I defined the target segment, designed the Arabic conversational experience and developed the original workflow's session checks, intent routing, lead capture and notification logic. The potential pilot targeted a Saudi broker specializing in warehouses. This repository includes a simplified, sanitized demonstration prepared from that prototype for reproducible technical review.

## Workflow

```mermaid
flowchart LR
    A[Manual trigger / synthetic inquiry] --> B[Seeded session context]
    B --> C{Duplicate fixture?}
    C -- Yes --> D[Ignore preview]
    C -- No --> E[AI response]
    E --> F[Validate structured output]
    F --> G{Route}
    G --> H[Qualified lead preview]
    G --> I[Human handoff preview]
    G --> J[Follow-up preview]
    G --> K[Information reply preview]
```

The AI response is deterministic in the public offline workflow. A separate locally tested variant called OpenAI using the original conversational instructions. Both variants use synthetic inputs and preview-only outputs, with no production messaging or database connections.

## Reproduce the offline demonstration

1. Download the [sanitized n8n workflow](workflows/nawaf-offline-demo.json).
2. Import it into a local n8n instance.
3. Open **Prepare Demo Scenario** and select a scenario by editing the `scenario` variable.
4. Execute the workflow and inspect the final branch output.

| Scenario | Expected routing |
| --- | --- |
| `qualified` | Qualified lead preview |
| `incomplete` | Follow-up preview |
| `human` | Human handoff preview |
| `duplicate` | Duplicate ignored |
| `info` | Information reply preview |

The offline version needs no API credentials. The duplicate fixture simulates an already-seen message; it is not persistent production deduplication.

## Validation evidence

Local n8n screenshots supplied by the project owner on December 25, 2026 show these successful runs:

| Demonstration | Observed outcome | One observed execution |
| --- | --- | --- |
| Offline, simulated AI | Qualified lead preview | 315 ms |
| Live OpenAI, synthetic input | Qualified lead preview | 5.59 s total |

The live run extracted a warehouse rental inquiry for Riyadh, an annual budget of SAR 80,000 and Arabic reply text from a synthetic customer message and seeded context. The workflow validated the structured response and selected the qualified lead branch. These are individual demonstration runs, not a performance benchmark or a measurement of business impact.

The original archive also includes an n8n visual capture showing session checks, agent routing and a configured lead-save branch. [Arabic landing page and illustrative conversation](evidence/nawaf-site.jpg).

## Limitations and security

- The public export is a portfolio demo, with synthetic fixtures, manual triggering and preview-only actions. No WhatsApp delivery, live customer records, broker notifications or actual lead persistence occur.
- The separate live AI variant has been tested for the qualified lead scenario; other live-model routes have not been verified. Its full prompt and original workflow exports are withheld.
- Original credentials and private endpoints are excluded. The original prototype would need further integration and duplicate-handling validation before deployment.
- No paid client deployment, revenue, conversion improvement or time-saving result is claimed.

[LinkedIn](https://www.linkedin.com/in/amrsallam1998) · [Portfolio](https://amr-sallam-portfolio.majorgiraffe128.chatgpt.site/)
