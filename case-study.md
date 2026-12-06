# Case study: a read-only Microsoft 365 security assessment

I designed and built a tool that assesses a small business's Microsoft 365
against the NCSC's Cyber Essentials, without being able to change anything,
and proves afterwards which fixes worked. It ran end to end against a
Business Standard test tenant in December 2026.

## The problem

Small UK businesses on Microsoft 365 Business Standard or Premium often need
Cyber Essentials, but it's hard to tell from the admin centres whether they'd
pass, or what to fix first. The open-source scanner this tool builds on is
thorough, but it's written for engineers, and it can mark a check as passed
when it couldn't read the setting. A small business needs a plain answer for
the owner, exact steps for whoever makes the changes, and proof afterwards
that the work was done.

## What it does

It runs [M365-Assess](https://www.powershellgallery.com/packages/M365-Assess/2.14.0),
pinned to 2.14.0, and six read-only collectors of its own. It checks their
results, then rates 18 versioned rules mapped to Cyber Essentials v3.3. From
the ratings it builds three reports: one for the owner, an implementation
pack for whoever makes the changes, and a before-and-after sign-off. See the
[example reports](examples/), built from synthetic data. Over 1,100
automated tests, on synthetic data only, cover the collectors, the rules,
the reports and the safety checks.

![Assessment pipeline](diagrams/assessment-pipeline.svg)

## Design decisions

I recorded 22 design decisions, each with its reasoning. The
[key decisions](architecture.md#key-decisions) are summarised with their
trade-offs. The ones that shaped it most:

- **Read-only by construction.** One Global Reader account that the client
  creates, read-only Graph requests, and no app registrations: the client's
  own admin grants read consent. Before collecting anything, the engine
  checks the account, the tenant, and that Global Reader is the account's
  only role. On the test tenant, these checks stopped a wrong account and an
  account with an extra role before anything was collected.
- **Unknown is never a pass.** Every rating comes from a rule stored as
  versioned JSON. When data can't be collected, because of the licence, a
  permission or something Microsoft doesn't expose, the result is "unknown",
  with the reason. Building the tool turned up 10 correctness issues in
  M365-Assess, such as Conditional Access checks that pass when the policies
  couldn't be read. The tool works around each one, and I've written up
  17 issues to report to the project.
- **Evidence you can check.** Each run is sealed: a SHA-256 hash for every
  file, read-only files, and the manifest's hash in an append-only ledger.
  Rating, reports and sign-off refuse evidence that has changed.
- **Client data kept apart.** It lives in a Windows account of its own,
  which other accounts on the PC can't read. The owner report gives counts
  and roles only. Only the implementation pack names accounts, and it's
  deleted at sign-off.

The [architecture and threat model](architecture.md) covers 12 threats
across 5 trust boundaries, each with its controls.

## Results on a test tenant

Two assessments of the test tenant on 1 December 2026, before and after a
fix, both rated with rules version 0.13.0:

| | Before | After |
| --- | --- | --- |
| Critical | 1 | 0 |
| High | 2 | 2 |
| Medium | 2 | 2 |
| Low | 1 | 1 |
| Unknown | 4 | 4 |
| Passed | 8 | 9 |
| Cyber Essentials automatic fails | 1 | 0 |

The critical finding was MFA not set up on every account, which Cyber
Essentials treats as an automatic fail. After checking both runs' evidence
against the ledger, the sign-off proved the fix: 1 fixed, 5 still open,
4 still unknown and nothing regressed. The four unknowns are reported as
gaps, not passes: two need Business Premium, one can't be read with
read-only access, and Microsoft doesn't show partner access to any
assessment tool. The owner report says how to check each one by hand.

## What's next

- Run it against a Business Premium tenant, with device checks through
  Intune.
- Run the tests automatically on every change.
