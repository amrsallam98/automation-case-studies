# Amr OS

**Category:** AI systems  
**Validation status:** Personal system in development

A locally hosted personal AI assistant for structured task delegation and workflow coordination.

## Business problem

Working across separate AI tools can fragment context, introduce repetitive handoffs and make multi-step tasks difficult to coordinate.

## My contribution

I designed and iteratively developed the local assistant with AI-assisted coding, integrating local components and exploring native agent delegation.

## Implementation overview

The system organizes chat, projects, tasks, workflows, agents and activity. A hybrid approach uses native agent capabilities alongside local workflow coordination and review controls.

### Conceptual workflow

```text
Task request -> Review & delegate -> AI generation -> Local actions -> Result
```

This summarizes intended workflow behavior; it is not a literal export.

### Technical decisions

- Local API and structured context management
- Task routing and specialized delegation
- Programmatic AI execution and local workflow steps
- Review controls and containerized local services

## Evidence and validation

A captured workflow shows one live Claude generation followed by three completed local steps: writing a note, creating a task and saving a checklist. Selected native agent delegation was also validated through controlled tests.

- [amr-workspace.jpg](evidence/amr-workspace.jpg): Workspace prototype in simulation mode. The interface supports chat, projects, tasks, workflows and agents.
- Captured test showing a live Claude draft and three completed local actions. (reviewed archived capture; binary withheld pending publication review).

## Limitations

This is a personal system under development, not an enterprise deployment. The workspace screenshot is explicitly in simulation mode; other model integrations remain exploratory or offline-tested.

## Technologies

Python, FastAPI, SQLite, Docker, Claude Code, Codex.

## Repository scope

Documentation only. No runnable workflow export or source code is included.
