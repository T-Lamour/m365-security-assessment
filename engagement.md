# How an engagement runs

The assessment is built around a consulting engagement with a small
business, from authorisation to removing access. This page describes how an
engagement is designed to run, and the controls at each step.

![Engagement lifecycle](diagrams/engagement-lifecycle.svg)

## 1. Scope and authorise

Before any access, the client signs a written authorisation, as section 17
of the Computer Misuse Act 1990 expects. Someone entitled to authorise
access signs it, and it names:

- the tenant, the account and its role
- the services read, and the time window
- how data is handled, and when access is removed

Data protection paperwork goes with it: processor terms under UK GDPR
Article 28, a privacy notice for the records kept, and the retention periods
below.

## 2. Set up read-only access

The client's own admin:

- creates a cloud-only account with the Global Reader role and no other
  admin roles
- grants Microsoft Graph admin consent for a fixed list of read-only
  permissions

A guide for the client's admin covers both steps, and how to undo them. The
assessor never registers an app, never holds a client secret, and keeps no
standing access.

## 3. Assess

- The assessor types the tenant domain and signs in as the Global Reader
  account. Before collecting anything, the engine checks the account, the
  tenant, that Global Reader is its only role, and that consent is granted.
  Any failure stops the run with nothing collected.
- Collection only reads, and the evidence is sealed as it's written. See
  [evidence integrity](architecture.md#evidence-integrity).
- Rating is offline and repeatable. Anything Microsoft 365 can't show is
  "unknown", with the reason and a way to check it by hand.

## 4. Report to three audiences

| Report | For | What it holds | Personal data |
| --- | --- | --- | --- |
| Owner report | The business owner | The overall position, Cyber Essentials readiness by theme, and the top fixes in order, with the business risk, effort and effect on staff of each. Also Secure Score, and licences the business may not need. | Counts and roles only |
| Implementation pack | Whoever makes the changes | Each fix in order (Now, Next, Later), with the accounts it affects, what to check first, portal steps checked against Microsoft Learn, how to undo it and how to prove it worked. Also a change-safety checklist. | Named accounts. It goes only to the person the client approves, and every copy is deleted at sign-off. |
| Sign-off report | The business owner, after the work | What's fixed, still open, regressed or newly found, and readiness before and after | Counts, and the client contact who confirmed an item |

See the [example reports](examples/), built from synthetic data.

## 5. Fix

The client's own IT, or the assessor as a paid service, makes the changes
from the implementation pack. Before any change, its change-safety checklist
covers:

- a named contact who can approve changes and reach staff
- a named admin account with the least role each change needs
- the audit log being on, and each setting's current value being noted
- legacy dependencies, such as scan-to-email printers, sorted out before old
  sign-in methods are blocked

Where a fix affects staff, the pack includes a message for them.

## 6. Re-assess and sign off

A second assessment runs every stage again, into a new evidence folder. The
first assessment's evidence is never changed. The sign-off compares the two,
finding by finding:

| Status | Meaning |
| --- | --- |
| Fixed | Failed or partly in place before, and passes now |
| Confirmed by the client | Microsoft 365 can't show it. The client confirmed it, and who and when are recorded. |
| Still open | Failed or partly in place both times |
| Regressed | Passed before, and fails now |
| Newly found | A check added since the first assessment, which fails |
| Still unknown | Couldn't be checked either time |

A client's confirmation never changes a rating. Microsoft Secure Score isn't
used as proof, because it can take a week or more to catch up with a fix.

## 7. Close

- The client removes the Global Reader account and the consent.
- Every copy of the implementation pack is deleted.
- Raw evidence is kept for the two latest assessments, and never for more
  than 25 months.
- The owner report, sign-off and rating summary are kept for 6 years
  (Limitation Act 1980).

## Standards and references

- NCSC, *Cyber Essentials Requirements for IT Infrastructure* v3.3. The
  reports show readiness only: only IASME certification bodies can certify.
- Computer Misuse Act 1990, section 17
- UK GDPR, Articles 28 and 32
- Microsoft Learn, for every portal step, each with the date it was checked
