# 2. Product overview and hiring flow

## Who uses it

| Person | Access | What they do |
| --- | --- | --- |
| Visitor | Public careers site | Reads open roles, applies, signs up for job alerts |
| Candidate | Private links sent by email, no account | Takes the aptitude test, answers the interview invitation, answers the offer |
| Interviewer | Private link per interview, no account | Reads the application and marks the candidate |
| Signatory (management) | Private link per document, no account | Reviews a document and signs it, or sends it back with a note |
| Admin (HR) | Email and password | Runs everything in the admin area |

Only admins have accounts. Everyone else gets a long, single-purpose private link that stops working when it is no longer needed. This keeps the experience simple for candidates and interviewers and keeps the attack surface small.

## The hiring flow

```mermaid
flowchart LR
    A[Vacancy opened] --> B[Application]
    B --> C{Shortlist?}
    C -- yes --> D[Aptitude test]
    C -- no --> X[Not selected]
    D --> E{Score and integrity OK?}
    E -- yes --> F[Discussion with interviewers]
    E -- no --> X
    F --> G{All interviewers say Yes?}
    G -- yes --> H[Offer written]
    G -- no --> X
    H --> I[Signed by a manager]
    I --> J[Candidate accepts and signs]
    J --> K[Hired]
```

Candidate statuses: New, Shortlisted, Aptitude test, Interview, Offer, Hired, plus On hold, Not selected and Withdrawn. Automatic steps only ever move a candidate forward, so an admin's decision is never undone by the system.

## Main features

### Careers site
- Headline, team world clocks, open roles with a team filter, perks, a picture of the levels, hiring steps and a job alert sign-up. Every text is editable.
- A skyline of houses with windows that light up, drawn in code, so the site loads fast and has no stock photos.
- Job pages with a facts box and the application form.

![Job page](../assets/screenshots/02-job-and-application-form.png)

### Applications
- One standard form for all roles, built with a simple form builder in the admin area (14 field types, widths, required flags, "show as a column in the candidate list"). A role can have its own copy.
- Each application keeps a copy of the questions it answered, so changing the form never changes old applications.
- Checks: real email and phone, dates in order, file type checked from the file's content, honeypot field, minimum time on the form, rate limit, one application per role.
- **Applied before:** matched by email or phone, with earlier test scores shown.
- **Internal blacklist:** matching applications are flagged for admins only; the person is never told.

### Screening
- Candidate list per role with status tabs, search, sort, chosen columns, test and integrity scores, and bulk actions (shortlist, invite to the test, invite to a discussion, not selected, change status, send an email, export CSV).

![Candidate list](../assets/screenshots/07-candidate-list.png)

### The candidate page
Everything about one person: answers and CV, status, timeline with notes and every email sent, earlier applications, test, interviews, offer and the final evaluation.

![Candidate page](../assets/screenshots/07b-candidate-page.png)

### Job alerts
Double opt-in sign-up by team. When a role opens for the first time, alerts go out in small batches through cron, each with an unsubscribe link.

### Emails
23 templates, all editable, with placeholders and buttons. Every email says it is automatic and gives a real contact address. Every send is logged on the candidate's timeline.

### Admin settings
General texts, application form, test defaults, levels, test areas, integrity rules, interviews, interviewers, signatories, offers, email texts, job alerts, Google connection, blacklist, admins and an audit log of every change.

![Settings: levels](../assets/screenshots/15-settings-levels.png)
