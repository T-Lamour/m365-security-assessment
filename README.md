# Microsoft 365 security assessment for small businesses

**A security architecture and consulting portfolio project**

I designed and built a read-only assessment that checks a small business's
Microsoft 365 against the NCSC's Cyber Essentials, explains the results to
the owner, gives whoever makes the fixes exact steps, and proves afterwards
which fixes worked.

The code is private. This repo shows the architecture, the threat model, how
an engagement runs, and example output built from synthetic data. I'm happy
to walk through the code in an interview.

![System context and trust boundaries](diagrams/system-context.svg)

## What it demonstrates

### Security architecture

- **Threat modelling.** 12 threats across 5 trust boundaries, each with its
  STRIDE category and controls. See the [threat model](architecture.md#threat-model).
- **Least privilege by design.** One Global Reader account that the client
  creates, read-only requests, and no app registrations. The sign-in is
  verified before anything is collected.
- **Integrity you can check.** Each run's files are hashed into a manifest,
  and the manifest's hash goes into an append-only ledger. Nothing is rated,
  reported or signed off from evidence that has changed. See
  [evidence integrity](architecture.md#evidence-integrity).
- **Data protection by design.** Client data is kept apart by Windows
  account separation, named users appear only where they're needed, and each
  kind of data has its own retention period.
- **Third-party risk.** The open-source engine it builds on had 10
  correctness issues, such as checks that pass when their data couldn't be
  read. The design contains each one, and I've written them up for the
  maintainers.
- **Recorded decisions.** Each design decision is recorded with its
  trade-off. See the [key decisions](architecture.md#key-decisions).

### Security consulting

- **Risk in business terms.** The owner report ranks fixes by priority, with
  the business risk, effort and effect on staff of each, and names no one.
- **Remediation people can follow.** Each fix has portal steps checked
  against Microsoft Learn, what to check first, how to undo it, and how to
  prove it worked.
- **Assurance.** A before-and-after sign-off proves each fix from fresh
  evidence.
- **Compliance mapping.** Results are mapped to Cyber Essentials v3.3.
  Anything Microsoft 365 can't show is reported as unknown, never as a pass.
- **Cost as well as risk.** It flags paid licences nobody uses, paid
  licences on blocked accounts, and licences that another of the same
  person's licences already includes.
- **Engagement governance.** Written authorisation first, access removed at
  the end, and data kept no longer than it's needed. See
  [how an engagement runs](engagement.md).

## Read more

| Page | What's in it |
| --- | --- |
| [Case study](case-study.md) | The problem, the design decisions, and results from a test tenant |
| [Architecture and threat model](architecture.md) | Components, the assessment pipeline, evidence integrity, trust boundaries, threats and controls, key decisions |
| [How an engagement runs](engagement.md) | The consulting process, from authorisation to removing access |
| [Example reports](examples/) | The owner report, implementation pack and sign-off, built from synthetic data for a fictional company |

## Diagrams

Standalone SVG files in [diagrams/](diagrams/). They scale to any size, and
can be opened in a browser, printed, or inserted into PowerPoint or Word.

| Diagram | Shows |
| --- | --- |
| [System context](diagrams/system-context.svg) | Who and what takes part, and the five trust boundaries |
| [Assessment pipeline](diagrams/assessment-pipeline.svg) | The seven stages, and the checks that stop a run |
| [Evidence integrity](diagrams/evidence-integrity.svg) | How evidence is sealed, and checked before each use |
| [Engagement lifecycle](diagrams/engagement-lifecycle.svg) | The consulting process, and who does what |

## At a glance

| | |
| --- | --- |
| **For** | Small UK businesses on Microsoft 365 Business Standard or Business Premium |
| **Standard** | NCSC Cyber Essentials v3.3 |
| **Built with** | PowerShell 7, Microsoft Graph, and M365-Assess 2.14.0 (pinned) |
| **Rules** | 18, stored as versioned JSON |
| **Tests** | Over 1,100, on synthetic data only |
| **Status** | Run end to end against a Business Standard test tenant. The Business Premium paths are built, but not yet run against a real tenant. |
