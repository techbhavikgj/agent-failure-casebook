# Failure Modes of LLM Agents on a Live Enterprise Portal: A Practitioner's Casebook

This casebook documents failure modes I have seen while running LLM agents in production on a live enterprise web portal. The portal is Indian Oil Corporation's SDMS distributor management system, which an LPG distributorship uses for its day-to-day work. Every case below comes from real operation, not a benchmark. Business figures, customer data and operational identifiers are left out on purpose. The focus is on how the failures happened, how they were caught and which controls now prevent them.

## System overview

An orchestrator agent hands work to background executor subagents and to a browser/computer-use subagent. Runs start either on a schedule or in response to an event. The agents can use a browser, a shell and file tools. Before each run, the agent loads the relevant **skills**: versioned procedure files stored in the repo. Actions that can't be undone go through human approval gates.

```mermaid
flowchart LR
    T[Scheduled / event-driven routine] --> O[Orchestrator agent]
    S[(Versioned skills)] -->|loaded each run| O
    O --> E[Executor subagents<br/>shell + file tools]
    O --> B[Browser / computer-use subagent]
    B --> P[SDMS web portal]
    V[(Credential vault)] -.->|fills fields, never enters model context| B
    E --> R[Reports / PDFs]
    O --> G{Irreversible action?}
    G -->|yes| H[Human approval / human submits]
    G -->|no| A[Proceed autonomously]
    O --> L[(Audit trail)]
```

### Workloads

- **Batch cash-memo invoicing.** Invoices are generated in batches, partitioned by service area.
- **Three-way stock reconciliation.** The agent reconciles the portal's stock ledger, the delivery register and plant delivery challans (AC4/SAP documents), then produces a daily PDF summary.
- **Physical inventory cycle counts.** The agent enters physical counts equal to book stock and checks that variance is zero. **A human presses Submit.**

## Incidents

### 1. Read-skew race between data sources

- **Symptom:** The sales total in the daily summary was off by one compared with the stock table.
- **Root cause:** The stock reports were pulled a few minutes before the delivery register. One transaction was posted in between, so the two reads reflected different points in time. Each source was correct on its own; together they described a state that never existed.
- **Detection:** A human noticed the mismatch while reviewing the summary.
- **Fix/Control:** The pull order is now fixed: the delivery register is read first and the stock reports last. A fail-closed invariant also runs before any output: *refill issue = sales = delivery-staff total*. If the invariant fails, the run re-pulls the data or stops and reports, rather than publishing.
- **Lesson:** An agent reading several live systems is effectively running a non-atomic transaction. Pick the read order on purpose, and check cross-source invariants that fail closed.

### 2. Plausible-but-incomplete outputs

- **Symptom:** Some exports and downloads looked complete but were truncated or were missing whole groups.
- **Root cause:** Pagination, timeouts and partial renders produced well-formed files with missing content. The agent accepted them because they looked right.
- **Detection:** Totals didn't match the portal's own summary figures.
- **Fix/Control:** Before an artifact is accepted, its page counts, line counts and totals are checked against an independent source, such as an on-screen count or a different report.
- **Lesson:** Looking correct is not evidence of being correct. Acceptance checks should rely on information that the process producing the artifact cannot fake.

### 3. Stale sessions

- **Symptom:** Some agent actions landed on a portal session that had already expired (sessions last about 40 minutes).
- **Root cause:** Long runs outlived the session, and the expiry page didn't always look like an error.
- **Detection:** Login pages or redirects appeared where data was expected, and some steps were missing their expected effects.
- **Fix/Control:** The agent now checks for expiry explicitly, re-authenticates through the vault and resumes from idempotent checkpoints. It checks which items are already done before acting, so nothing is ever posted twice.
- **Lesson:** Treat environment state as something that can expire at any moment. Retries are only safe when the operations are idempotent.

### 4. Instruction drift over long runs

- **Symptom:** In long multi-step runs, the agent gradually departed from the intended procedure: it skipped checks or changed the order of steps.
- **Root cause:** Over long contexts, ad-hoc prompting loses priority to whatever is most recent or most salient.
- **Detection:** Comparing run logs against the expected procedure.
- **Fix/Control:** Procedures are written down as versioned skills and loaded the same way at the start of every run. After each incident review, the relevant skill is updated.
- **Lesson:** Procedure should live in versioned artifacts, not in the conversation. Incident reviews should produce diffs to those artifacts.

### 5. Prompt injection from third-party pages

- **Symptom:** Live third-party web pages contained hidden instructions aimed at the agent.
- **Root cause:** A browsing agent takes in untrusted text in the same channel as its instructions.
- **Detection:** Untrusted content is fenced off, so the agent recognised the instructions as data.
- **Fix/Control:** The instructions were not executed. They were reported to the operator.
- **Lesson:** Everything fetched from outside is data. When content asks for an action, the right response is to escalate to a human, not to comply.

## Control design

- **Reversibility-based gating.** Reversible actions run on their own. Submissions, outbound messages and financial actions need explicit human approval.
- **Human commits regulated submissions.** The agent prepares and verifies, and a human submits.
- **Credentials in a vault.** Credentials are filled in by tooling and never enter the model's context.
- **Untrusted-content fencing.** External content is marked as data, so it can't act as instructions.
- **Audit trail.** Agent actions and outputs are logged so runs can be reviewed.
- **Incident-review loop.** Every failure ends in an updated skill, invariant or gate.

## Open research questions

1. **Self-verification of confident errors.** How can an agent detect outputs that are confident, well-formed and wrong (as in cases 1 and 2) without an independent ground truth always being available?
2. **Trusted monitoring.** How well can weaker models, or non-expert human operators, monitor a stronger agent, and which signals actually help them?
3. **Scope enforcement for non-expert operators.** How can a system keep an agent within its intended scope when the person operating it can't write formal policies?
4. **Evals from real incidents.** Can incident logs like these be turned into reproducible evaluations that test for read-skew, silent truncation, session expiry, drift and injection?

## About the author

**Bhavik Lal** is a former TCS Systems Engineer who worked as a system administrator and BWise GRC configurator for GE Corporate Internal Audit. He builds a C#/SQLite ERP and runs LLM agents in production.
LinkedIn: https://www.linkedin.com/in/lalbhavik1994 · GitHub: [techbhavikgj](https://github.com/techbhavikgj)
