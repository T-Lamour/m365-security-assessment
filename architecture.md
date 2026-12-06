# Architecture and threat model

How the assessment is built, where its trust boundaries are, what could go
wrong at each, and the controls for each threat.

## Design goals

1. **Never change a client's tenant.** The tool only reads.
2. **Least privilege.** One Global Reader account that the client creates,
   no app registrations, and consent granted by the client's own admin.
3. **Evidence you can stand behind.** Every file is hashed and sealed when
   it's collected, and checked again before it's used.
4. **Ratings that don't move.** Every rating comes from a versioned rule,
   never from judgement on the day.
5. **Client data stays where it belongs.** It's kept in a Windows account of
   its own, for no longer than it's needed.

## System context

![System context and trust boundaries](diagrams/system-context.svg)

| Component | What it does |
| --- | --- |
| Preflight | Checks the toolchain, pinned module versions and every safety check. It never connects to a tenant. |
| Engine | Signs in, verifies the sessions, runs M365-Assess and its own collectors, and seals the evidence. |
| Collectors | Read-only Microsoft Graph collectors for what M365-Assess can't supply on Business Standard: MFA coverage, admin and break-glass accounts, password policy, consent and guest settings, Secure Score and licences. |
| Correctness layer | Decides which M365-Assess results to trust. Only Pass and Fail are trusted. Anything else is unknown, with a reason. |
| Rules | 18 rules stored as JSON data with a version number, the Cyber Essentials v3.3 mapping, and the Secure Score and licence lists. |
| Rating | Checks the evidence, rates every rule, applies the assessor's input, and writes the results and a summary. |
| Report builders | Build the owner report and the implementation pack from fixed wording. |
| Sign-off | Compares two rated assessments for the client's sign-off. |
| Pre-commit check | Rejects any commit that stages client data, whoever makes it. |

## The assessment, step by step

![Assessment pipeline](diagrams/assessment-pipeline.svg)

Each stage checks the one before it, and a failed check stops the run
rather than giving a weaker result.

- **Before collecting anything,** the engine checks the signed-in account,
  the tenant, that Global Reader is the account's only role, that every
  permission is consented, and that Exchange is signed in to the same
  account and tenant. If any check fails, it disconnects without writing
  evidence.
- **Before rating, reporting or sign-off,** the evidence is checked against
  its manifest and the ledger.
- **The assessor's own input never changes a rating.** A severity override
  changes a finding's priority, with a reason. A client's confirmation
  records who checked a setting Microsoft 365 can't show, and when.

## Evidence integrity

![Evidence integrity](diagrams/evidence-integrity.svg)

- Each run is written to its own folder, which is never reused.
- The run's `manifest.json` records:
  - the run status, and any collector that didn't finish
  - the verified identities
  - module versions and the engine's commit
  - the scope
  - the SHA-256 hash of every file
- The files are then set read-only, and the manifest's hash is appended to a
  ledger outside the run folders.
- Rating, reports and sign-off all check the evidence again before using it.
  The reports record the manifest hash and rules version they were built
  from.
- The ledger outlives the raw evidence, so a sign-off can still be verified
  after old evidence has been deleted.

## Trust boundaries

| Boundary | Between | What crosses it |
| --- | --- | --- |
| **B1** | The client's tenant and the engine | Read requests out, tenant data in |
| **B2** | The assessing and development Windows accounts | Nothing: the data root is readable only by the assessing account |
| **B3** | The code repository and client data | Code, rules, templates and synthetic samples only |
| **B4** | The evidence and the reports | Tenant values, such as names, settings and policy text, which are untrusted |
| **B5** | M365-Assess's output and the ratings | Another tool's results, which aren't assumed to be right |

## Threat model

Each threat has its STRIDE category. Denial of service isn't modelled: the
tool runs on demand, so an outage delays an assessment without harming the
client.

| # | Threat | STRIDE | Boundary | Controls |
| --- | --- | --- | --- | --- |
| T1 | The tool changes a client's tenant, through a bug or an injected instruction. | Tampering | B1 | Reads only: Graph `GET` requests and read-only cmdlets. The Global Reader role can't make changes anyway. The tool never registers apps or grants consent. Collectors can only call a GET-only function the engine gives them, and tests check every address each one reads. Secure Score's control profiles, which also accept `PATCH`, are only ever read. |
| T2 | An assessment runs as the wrong account or against the wrong tenant, such as a break-glass, guest or partner account, or mixes evidence from two tenants. | Spoofing | B1 | Before collecting anything, the engine checks the account, the tenant, that Global Reader is its only role, that every permission is consented, and that Exchange is signed in to the same account and tenant. The assessor types the tenant domain to confirm it. On a test tenant, a wrong account and an extra role both stopped the run before collection. |
| T3 | Left-over app credentials give more access than Global Reader, or tokens are left on disk. | Elevation of privilege | B1 | Preflight fails on any saved connection profile or certificate. The engine collects only through the sessions it has verified. The Graph session is held in memory only, and disconnected however the run ends. |
| T4 | Evidence is changed after collection, or a report is built from different evidence. | Tampering | B4 | Every file's SHA-256 hash goes in the run's manifest. Files are set read-only, and the manifest's hash goes in a ledger outside the run folder. Rating, reports and sign-off all check the evidence against both first. |
| T5 | A check that couldn't be read is reported as a pass, giving false assurance. | Tampering | B5 | The run status comes from every collector's own summary. Only Pass and Fail are trusted from M365-Assess, and a pass whose collector didn't finish becomes unknown. Missing data is always unknown, with the reason. |
| T6 | Ratings drift, or can't be explained later. | Repudiation | B5 | Ratings come from rules stored as JSON, with a version number. Reports refuse results made with older rules. An assessor's override changes the priority only, with a reason, and never the rating. Ratings and wording never come from AI. |
| T7 | Hostile text in tenant data, such as a display name or a policy description, injects markup or links into a report. | Tampering | B4 | Evidence is treated as data, never as instructions. Every value is HTML-encoded, and templates are filled in a single pass. Reports have no scripts, and the implementation pack links only to Microsoft Learn. |
| T8 | Client data is committed to the code repository or pushed to GitHub. | Information disclosure | B3 | Client data lives outside the repository and outside OneDrive. A git pre-commit check rejects client data whoever commits. Preflight checks the repository holds none. Tests and samples use synthetic data only. |
| T9 | Client data is read by another account or program on the assessor's PC. | Information disclosure | B2 | The data root is readable only by the assessing Windows account and the system. Everyday work, including development, happens in another account, which Windows keeps out. Preflight checks this from both accounts. The disk is encrypted. |
| T10 | Named users are over-shared. | Information disclosure | B4 | The owner report shows counts and roles only, and a test checks it holds no email address. Named accounts appear only in the implementation pack, which goes to the person the client approves and is deleted once the work is signed off. |
| T11 | Data is kept longer than it's needed. | Information disclosure | B2 | Each kind of data has its own retention period: raw evidence for the two latest assessments (25 months at most), the implementation pack until sign-off, and the engagement record for 6 years. |
| T12 | A dependency changes during an engagement. | Tampering | B1, B5 | M365-Assess is pinned to 2.14.0. Every module version is locked, checked by preflight and recorded in each manifest. One M365-Assess section is left out, because it installed an unpinned module mid-run. |

## Data and how long it's kept

| Data | Holds | Kept for |
| --- | --- | --- |
| Raw evidence and its manifest | Personal data: user names, roles, sign-in and mailbox settings | The two most recent assessments, never more than 25 months |
| Full rule results | Evidence values quoted in the detail | As long as the evidence |
| Implementation pack, every copy | Named users | Until the work is signed off |
| Owner report, sign-off, rule summary and the assessor's input | Counts and roles, and the client contact who confirmed an item | 6 years after the engagement (Limitation Act 1980) |
| Code, rules, templates and synthetic samples | No client data | No limit |

## Key decisions

| Decision | Why | Trade-off accepted |
| --- | --- | --- |
| Read through one Global Reader account, which the client's own admin creates and grants read-only consent for. | Least privilege, and the client keeps control: they can see and remove the access at any time. No app registration or client secret is left behind. | A few settings Global Reader can't see are reported as unknown, with a check the client can do by hand, rather than asking for more access. |
| Build on an open-source engine, but don't trust its results. | M365-Assess already reads most of what's needed. A correctness layer trusts only its Pass and Fail results, and the tool's own collectors fill the Business Standard gaps. | The correctness rules are tied to one pinned version, so every upgrade has to be checked again. |
| Pin every dependency. | An assessment has to be repeatable. Module versions are locked, checked before each run, and recorded in each manifest. | Upgrades are deliberate work, never automatic. |
| Store the rating rules as versioned JSON data, not code. | Every rating can be traced to a rule and a version, and the rules can be reviewed without reading code. | New kinds of check mean extending the rule format. |
| Report missing data as unknown, never as a pass. | False assurance is worse than a visible gap. | The client sees more unknowns, each with a way to check it by hand. |
| Seal evidence with hashes and an append-only ledger. | Results have to stand up later. The ledger outlives deleted evidence, so a sign-off can still be verified. | A run folder can't be edited or reused, so a correction means a new run. |
| Keep client data in a Windows account of its own. | Software checks on file paths kept missing new routes to the data. Windows permissions are a stronger boundary. | Two Windows accounts, and the assessing account needs its own copy of the code. |
| Write three reports for three audiences. | The owner needs decisions, the person making the fixes needs steps, and both need proof. Named users appear only where they're needed. | Three documents to keep consistent. A test checks the owner report holds no email address. |
| Give portal steps only, checked against Microsoft Learn. | The client's IT can follow and check every step, and the tool never ships scripts that change a tenant. | Steps have to be checked again as Microsoft changes its portals, so each records when it was last checked. |
| Use fixed, reviewed wording, and no AI. | Reports have to be repeatable and explainable, and client data must never go to an AI service. | Changing the wording means changing the rules or templates, with a review. |
| Show Microsoft Secure Score, but never use it as proof. | Clients know it, but its points are capped, mostly all-or-nothing, and can lag a fix by a week or more. The report marks the points the client's licence can't reach. | The report has to explain two different measures. |

## Accepted limits

- **Some settings aren't visible to Global Reader,** such as the audit log
  configuration and partner relationships. Adding roles would break least
  privilege, so these are reported as unknown, with how the client can check
  them, and the client's confirmation can be recorded.
- **M365-Assess is third-party software,** provided "as is". The
  correctness layer, the pinned version and the issues written up for its
  maintainers limit the risk.
- **Windows account separation relies on the PC's administrators.** An
  administrator can take ownership of the data root, so elevated sessions
  are kept to a minimum.
- **The Business Premium paths are built,** but not yet run against a real
  Business Premium tenant.
