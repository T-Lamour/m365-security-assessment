# Example reports

The assessment's three reports, built from synthetic data for a fictional
company, Contoso Example Ltd, by the same rating, comparison and report code
as a real assessment. They contain no real client data, and each page says
so in a banner at the top.

| File | For | What it shows |
| --- | --- | --- |
| [owner-report.html](owner-report.html) | The business owner | The overall position, Cyber Essentials readiness, the top fixes in order, the licences the business may not need, and what was checked. Counts and roles only. |
| [implementation-pack.html](implementation-pack.html) | Whoever makes the changes | Each fix with the accounts it affects, portal steps checked against Microsoft Learn, how to undo it and how to prove it worked. |
| [sign-off.html](sign-off.html) | The business owner, after the work | What's fixed, what's still to do and what the client confirmed, with Secure Score before and after, comparing the first assessment with a second one. |

Both assessments are simulated. Each is the sample's evidence, changed and
rated by the same rules, with figures that follow a Business Standard test
tenant:

- **The first** has Security Defaults off, 11 unassigned paid licences and a
  Secure Score of 37%.
- **The second** makes the fixes. It clears all the critical and high
  findings and both Cyber Essentials automatic fails, and Secure Score rises
  to 58%. The synced admin account is still to do, and the client confirmed
  partner access.

Each report is a single HTML file with no scripts and nothing loaded from
the internet. On GitHub, download a file and open it in a browser. On the
project's GitHub Pages site, the reports open directly.

"Your business name" is a placeholder for the assessor's own brand.
