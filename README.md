# Talent Acquisition Portal: a case study

| | |
| --- | --- |
| **Client** | A 24/7 short-term rental management company (name withheld) |
| **Type** | In-house recruitment portal, live in production |
| **Built** | October 2026: version 1.0 to 2.6 in 8 days |
| **Status** | In use for hiring |

This repository describes how we designed and built the company's own recruitment portal. It covers the hiring problem, the product, the architecture, the main decisions and what we learned. **The source code is private and is not included.** The client is not named. Every screenshot comes from a demo copy branded "Demo Rentals" and filled with made-up people and data.

![Careers site](assets/screenshots/01-careers-home.png)

---

## The problem

The company hires for guest experience, operations, pricing and administration roles. Most new joiners are freshers in Bangladesh who will serve guests around the world, 24/7. The company needed a hiring process that:

- keeps every application for every role in one place, in one format;
- checks English, judgement and honesty before anyone spends time on an interview;
- makes a written test hard to copy, paste or hand to someone else;
- keeps interview times, interviewer marks and decisions together;
- sends offer letters that are signed online by both sides, with a record that holds up later;
- costs almost nothing to run, on the hosting the company already has.

## The solution

One portal that covers hiring from the job post to the signed offer:

| Step | What the portal does |
| --- | --- |
| Attract | A branded careers site with open roles, world clocks of the teams, perks, job alerts by email |
| Apply | One application form for every role (editable without code), CV upload, spam and duplicate checks |
| Screen | Candidate list per role with filters, sorting, custom columns and bulk actions |
| Test | A timed **aptitude test** in a chat format, with the difficulty set by the role's level (0 to 10), integrity monitoring and AI scoring |
| Interview | Google Calendar invitations with Meet links, candidate replies (confirm, decline, ask for a new time), private evaluation links for interviewers |
| Offer | Offer letters on the company letterhead, signed first by a manager, then accepted and signed by the candidate online, with a sealed PDF |

## Highlights

- **Aptitude test that adapts to the role.** Each vacancy has a position level from 0 (students) to 10 (directors). The level sets the difficulty, focus, length and scoring standard. [Read more](docs/04-aptitude-test.md)
- **Fair and private by design.** Questions come from a reviewed question bank, the AI scores against written answer guides, and an admin can override any score with a note. [Read more](docs/05-ai-scoring-and-question-bank.md)
- **Zero-cost AI.** Scoring runs on Cloudflare Workers AI's free daily allowance, with automatic waiting and retry when it runs out. [Read more](docs/05-ai-scoring-and-question-bank.md)
- **Integrity without spyware.** The test blocks copy and paste and records what browsers can see (leaving the window, writing tools, text appearing without typing), then turns it into an integrity score with a full timeline. [Read more](docs/04-aptitude-test.md)
- **E-signature built in.** A general signing system lets any management signatory sign any document. Offers go to the signatory first and reach the candidate automatically once signed. [Read more](docs/07-offers-and-e-signature.md)
- **Small, fast, cheap to run.** Plain PHP and MariaDB on shared cPanel hosting. No framework, no build step, no monthly software fees.

## Screens

| | |
| --- | --- |
| ![Aptitude test chat](assets/screenshots/05-aptitude-test-chat.png) Candidate taking the aptitude test | ![Test report](assets/screenshots/09-aptitude-test-report.png) The scored report for admins |
| ![Candidate list](assets/screenshots/07-candidate-list.png) Candidates for one role, with test and integrity scores | ![Interviewer evaluation](assets/screenshots/08-interviewer-evaluation.png) Private evaluation page for an interviewer |
| ![Signatory page](assets/screenshots/12-signatory-signing-page.png) A manager reviews and signs the offer | ![Signed offer](assets/screenshots/17-signed-offer-pdf.png) The signed PDF on the company letterhead |

All screens: [SCREENSHOTS.md](SCREENSHOTS.md)

## In numbers

| | |
| --- | --- |
| Releases | 17 (1.0 to 2.6) between 20 and 27 October 2026 |
| Database changes | 10 automatic migrations, 23 tables |
| Pages and actions | 97 routes |
| Email templates | 23, all editable by admins |
| Position levels | 11 (0 to 10), in 4 level groups |
| Test areas | 7 skill areas plus typing speed |
| Starter question bank | 208 questions and typing passages, written for freshers |
| AI cost per test | Free within the daily allowance (about 15 to 30 tests a day) |

## Read the case study

1. [Context and goals](docs/01-context-and-goals.md)
2. [Product overview and hiring flow](docs/02-product-overview.md)
3. [Architecture](docs/03-architecture.md)
4. [The aptitude test](docs/04-aptitude-test.md)
5. [AI scoring and the question bank](docs/05-ai-scoring-and-question-bank.md)
6. [Interviews and evaluations](docs/06-interviews-and-evaluations.md)
7. [Offers and e-signature](docs/07-offers-and-e-signature.md)
8. [Security, privacy and fairness](docs/08-security-privacy-and-fairness.md)
9. [Delivery timeline](docs/09-delivery-timeline.md)
10. [Challenges and how we solved them](docs/10-challenges-and-solutions.md)
11. [Results, lessons and next steps](docs/11-results-and-next-steps.md)

## Tech stack

PHP 8.2 · MariaDB 10.11 · vanilla JavaScript and CSS · cPanel shared hosting (LiteSpeed) · Google Apps Script (Calendar, Meet and Sheets) · Cloudflare Workers AI (OpenAI and Anthropic as paid options) · FPDF for PDFs

## My role

**Md Solaiman Hawlader**, product owner and project lead. I set the requirements and hiring rules, the position levels and the test design, reviewed every release, tested the candidate journey and ran the rollout. The portal was built with AI-assisted development (Claude by Anthropic) under my direction.

## About this repository

This is a case study only. It contains no source code, no credentials, no real candidate data and no test questions in use. The "Demo Rentals" name and logo in the screenshots are placeholders. See [LICENSE.md](LICENSE.md).
