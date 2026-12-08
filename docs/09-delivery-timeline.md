# 9. Delivery timeline

The portal went live on day one and then improved in small releases, each one tested locally, deployed file by file and checked on the live site.

```mermaid
gantt
    title Releases, October 2026
    dateFormat YYYY-MM-DD
    axisFormat %d %b
    section Foundation
    1.0 First release            :milestone, 2026-10-20, 0d
    1.1 Fixes after first live run :milestone, 2026-10-20, 0d
    1.2 Position levels 0 to 10  :milestone, 2026-10-21, 0d
    1.3 New design               :milestone, 2026-10-21, 0d
    section Hiring workflow
    1.4 Alerts, blacklist, discussions, evaluations :milestone, 2026-10-22, 0d
    1.5 Question bank and free AI scoring :milestone, 2026-10-22, 0d
    1.6 Bank grows to 208        :milestone, 2026-10-22, 0d
    1.7 Google Sheet sync        :milestone, 2026-10-22, 0d
    1.8 Automatic sheet pairing  :milestone, 2026-10-22, 0d
    1.9 Email footer             :milestone, 2026-10-24, 0d
    section Offers
    2.0 Offer letters            :milestone, 2026-10-26, 0d
    2.1 Email buttons, letter    :milestone, 2026-10-27, 0d
    2.2 General e-signature      :milestone, 2026-10-27, 0d
    2.3 to 2.5 Letter layout and letterhead :milestone, 2026-10-27, 0d
    2.6 Reliable uploads         :milestone, 2026-10-27, 0d
```

| Version | Date | What changed |
| --- | --- | --- |
| 1.0 | 20 Oct | Careers site, applications, admin area, chat aptitude test, Google Calendar invitations |
| 1.1 | 20 Oct | Fixes after the first live run: sign-in, email sending, Google bridge, cron |
| 1.2 | 21 Oct | Position levels 0 to 10 and level groups for the test |
| 1.3 | 21 Oct | New visual identity: night skyline, lamp-amber buttons, headline font |
| 1.4 | 22 Oct | No-reply sender, job alerts, applied-before check, blacklist, fresher or skilled invitations, interviewers, discussion replies with new-time requests, interviewer evaluation |
| 1.5 | 22 Oct | Question bank and scoring on Cloudflare Workers AI's free tier |
| 1.6 | 22 Oct | 100 more fresher questions (208 in total), "no calculator" rule |
| 1.7 | 22 Oct | Question bank kept in a Google Sheet, synced with a preview; CSV import |
| 1.8 | 22 Oct | Sheet connection pairs itself; no secret copied by hand |
| 1.9 | 24 Oct | New email footer text |
| 2.0 | 26 Oct | Offer letters with online acceptance, ID upload, drawn signature and signed PDF |
| 2.1 | 27 Oct | Buttons in every email; a warmer, more formal letter; one-page signed PDF |
| 2.2 | 27 Oct | General signing system for any document; offers signed by a manager first |
| 2.3 | 27 Oct | Company signature closes the letter, candidate signs under Acceptance |
| 2.4 | 27 Oct | Letter closes with "Sincerely," like a real letter |
| 2.5 | 27 Oct | Letterhead matching the printed company pad |
| 2.6 | 27 Oct | Uploads sent separately with a progress bar, after a hosting firewall blocked one candidate (see [challenges](10-challenges-and-solutions.md)) |

## How we worked

- **Requirements in plain words** from the owner, turned into small, testable changes.
- **Local testing first:** a full copy with a local database and a fake mail server, end-to-end browser tests with Playwright for every candidate-facing page (desktop and phone).
- **Careful deploys:** only changed files were uploaded, each checked by SHA-256 before and after, then verified on the live site. A copy of every release was kept, numbered by version.
- **Self-upgrading database:** 10 migrations ran automatically on live with no downtime.
- **Live tests never touched real people:** no test offers or emails went to real candidates.
