# 3. Architecture

## Principles

- **Boring, portable technology.** Plain PHP 8 and MariaDB, no framework, no Composer packages, no JavaScript build. It runs on any cPanel host and is easy to read and change.
- **Only the web folder is public.** Code and uploaded files sit next to the web root, outside it, and are also blocked by server rules.
- **Everything editable lives in the database.** Every text, form, email, level, question and rule has a built-in default and can be changed by admins. A saved value overrides the default; "restore the default" removes it.
- **The database upgrades itself.** Each release carries its own schema migrations, which run once on the first request after upload.
- **Times in UTC, shown in the company time zone.**
- **Private links instead of accounts** for candidates, interviewers and signatories.

## System context

```mermaid
flowchart TB
    subgraph People
        V[Visitors and candidates]
        I[Interviewers]
        S[Signatories]
        A[Admins]
    end
    subgraph Hosting["Shared cPanel hosting"]
        W[Web front controller]
        DB[(MariaDB)]
        FS[(Private file storage)]
        C[Cron every 5 minutes]
    end
    subgraph Google["Google Apps Script web apps"]
        GC[Calendar bridge: events and Meet links]
        GS[Question sheet sync]
    end
    AI[Cloudflare Workers AI<br/>or OpenAI or Anthropic]
    M[Email: server mail or SMTP]

    V --> W
    I --> W
    S --> W
    A --> W
    W --> DB
    W --> FS
    C --> DB
    W -- signed requests --> GC
    W -- signed requests --> GS
    W --> AI
    C --> AI
    W --> M
    C --> M
```

## Inside the application

```mermaid
flowchart LR
    R[Request] --> FC[Front controller]
    FC --> MIG[Run pending migrations]
    MIG --> RT[Router: method + path]
    RT --> SEC[Security headers, session,<br/>sign-in and CSRF checks by access type]
    SEC --> CT[Controller]
    CT --> LIB[Domain libraries]
    LIB --> DB[(Database)]
    CT --> VW[View inside a layout]
```

Four access types decide what each route needs:

| Access | Used for | Checks |
| --- | --- | --- |
| public | Careers site, apply, job alerts | Form tokens and rate limits |
| token | Test, interview reply, evaluation, offer, signing | The private link itself, a per-page form key, rate limits; no session |
| guest | Sign-in, password reset | CSRF token, rate limits |
| admin | The admin area | Signed-in session and CSRF token |

The code is split by job: one library per domain (applications, aptitude test, AI, question bank, interviews, Google, offers, signing, job alerts, mail, forms, uploads, views) and one controller per area. Views are plain PHP templates inside a few layouts (careers site, admin, test and private-link pages, print).

## Data model (simplified)

```mermaid
erDiagram
    VACANCY ||--o{ APPLICATION : receives
    APPLICATION ||--o{ FILE : uploads
    APPLICATION ||--o{ ACTIVITY : timeline
    APPLICATION ||--o{ ASSESSMENT : takes
    ASSESSMENT ||--o{ ASSESSMENT_MESSAGE : chat
    ASSESSMENT ||--o{ ASSESSMENT_EVENT : integrity
    VAULT_QUESTION ||--o{ ASSESSMENT_MESSAGE : "asked as"
    APPLICATION ||--o{ INTERVIEW : has
    INTERVIEW ||--o{ INTERVIEW_PANEL : "marked by"
    INTERVIEWER ||--o{ INTERVIEW_PANEL : joins
    APPLICATION ||--o{ OFFER : receives
    SIGNATORY ||--o{ SIGN_REQUEST : signs
    OFFER ||--o{ SIGN_REQUEST : "needs"
```

23 tables in total, including admins, settings, email templates and log, audit log, job alert subscribers, blacklist and rate limits. Flexible parts (answers, test settings, AI results, scorecards) are stored as JSON next to fixed columns, so forms and scorecards can change without schema changes.

## Background work

Shared hosting has no queue, so:

- **Cron every 5 minutes** closes tests whose time ran out, retries stuck scoring, scores finished tests and sends job alerts in small batches.
- **Right after a test ends**, scoring also starts in the same request, after the response has been sent to the candidate, so admins usually get the report within a minute.
- Database locks make sure the same test is never scored twice at once.

## Integrations

| Integration | Why | How |
| --- | --- | --- |
| Google Calendar and Meet | Interview invitations with Meet links from the company account | A small Google Apps Script web app owned by the company account; every request is signed with a shared secret, time-limited and single-use |
| Google Sheets | HR keeps the question bank in a spreadsheet they already know | A second Apps Script bound to the sheet; the portal reads it, shows a preview of changes and applies them only after approval; the secret is exchanged automatically the first time |
| Cloudflare Workers AI | Free AI scoring | REST API with an account token; usage tracked against the daily free allowance |
| OpenAI or Anthropic | Paid alternatives, switchable in settings | Same internal interface, model lists per level with automatic fallback |
| Email | All candidate and admin emails | Server mail or SMTP, HTML and plain text, attachments for signed PDFs |

## Front end

- One CSS file with colour tokens, a self-hosted headline font and print rules for letters.
- Four small JavaScript files: careers site, admin helpers, the test chat and the signature pad. Every admin page also works without JavaScript.
- Strict Content Security Policy: scripts only from files on the same site, no inline scripts.
