# Ethan Maynor

**AI Workflow Automation | Business Process Improvement | Enterprise Solution Delivery**

[Connect on LinkedIn](https://www.linkedin.com/in/ethan-maynor-0a1116105)

I’ve spent eight years designing and delivering systems for government healthcare and human services programs. One question keeps coming up in my work. Which decisions can a system make reliably, and when should someone step in?

I explore that question in independent projects. A sales rep needs to know why an event deserves a closer look. A contractor needs a bid that reflects exactly what was agreed. Sometimes the most useful change is a better question on a paper form.

## Featured projects

| Project | The business problem | What it demonstrates |
|---|---|---|
| **[Sales Intelligence](https://github.com/emaynor-hub/sales-intelligence)**<br>Pilot · [Try the workflow](https://github.com/emaynor-hub/sales-intelligence/blob/main/workflow.md) | Which trade shows deserve a sales rep's time? AI-assisted research feeds a short, prioritized queue, and the rep makes the final call. | Workflow automation, decision support, prioritization logic, human-in-the-loop design |
| **[AI-Assisted Software Delivery](https://github.com/emaynor-hub/ai-assisted-software-delivery)**<br>Case study, with runnable tests | A draft board could reveal a pick too early. I directed AI-assisted changes and defined tests for what the audience should see. | Requirements management, AI-assisted development, regression testing, release control |
| **[Renovation Estimate to Bid](https://github.com/emaynor-hub/renovation-estimate-to-bid)**<br>Work in progress | How does a contractor's handwritten walk-through become a clear customer bid? User research replaced my first design with a simpler one the owner preferred. | User discovery, process mapping, data extraction design, validation controls |
| **[Career & Résumé Studio](https://github.com/emaynor-hub/career-resume-studio)**<br>Reusable prompt workflow | How do you tailor a résumé without AI inventing qualifications? Separate roles gather evidence, draft and independently review every claim. | Workflow design, prompt engineering, requirements traceability, AI evaluation |


## How I decide what to automate

```mermaid
flowchart TD
 A[Map the task with the user] --> B{What does the step need?}
 B -->|Fixed rules| C[Apply business logic]
 B -->|Unstructured text| D[Extract facts with supporting evidence]
 B -->|Judgment| E[Ask a reviewer]
 C --> F{Checks pass?}
 D --> F
 F -->|No| E
 E -->|Correct| F
 E -->|Decline| G[Record reason and stop]
 F -->|Yes| H[Route for approval or execute a permitted action]
 H --> I[Review errors and refine the process]
```

## What I’m learning

I’m exploring agentic AI through small, testable tasks. In [Sales Intelligence](https://github.com/emaynor-hub/sales-intelligence/blob/main/workflow.md), I’m interested in whether a model can request the correct record, interpret incomplete evidence and stop for review before anyone acts on a lead.

## Credentials

- Microsoft Azure AI Fundamentals (AI-901)
- Anthropic Claude Certified Associate – Foundations
