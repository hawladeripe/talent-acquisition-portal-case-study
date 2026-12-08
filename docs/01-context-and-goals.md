# 1. Context and goals

## The company

The client is a short-term rental management company. It runs vacation homes for owners in several countries and gives their guests human care 24 hours a day. Much of the team works from Bangladesh. The company's name is withheld in this case study.

## Who we hire

- Mostly **freshers**: recent graduates with no short-term rental, hospitality or customer service background.
- Roles from part-time students to directors, so one fixed test cannot fit everyone.
- People who will write to guests from many countries, often at night, so **written English, calm judgement and honesty** matter more than a CV.

## Goals

| Goal | How we would know |
| --- | --- |
| One place for every application | Every candidate, file, test, interview and offer reachable from one candidate page |
| Screen before interviewing | A scored, comparable aptitude test for every shortlisted candidate |
| A test that is hard to cheat | Copy and paste blocked, other behaviour recorded and summarised as an integrity score |
| Difficulty that fits the role | The same test engine for a part-time student and a director, with a different standard for each |
| Less admin work | Bulk actions, automatic emails, calendar invitations, no copying data between tools |
| Signed offers online | Offer accepted and signed on any phone or computer, with a tamper-evident PDF |
| No new running costs | Runs on the existing cPanel hosting; AI scoring on a free tier |
| Editable by HR without a developer | Forms, emails, levels, questions and letter text all changed in the admin area |

## Constraints

- **Budget:** no paid SaaS and, ideally, no paid AI API.
- **Hosting:** the company's existing cPanel shared hosting, shared with the HR portal, so no containers, queues or background workers beyond cron.
- **Speed:** a working first version within days, then weekly or daily improvements.
- **Separation:** separate from the internal HR portal, with its own database and admin accounts.
- **Privacy:** candidate documents must never be reachable from the web, and ID copies must never be emailed.

## What was out of scope

- A public API or integrations with job boards.
- Payroll or onboarding after the offer (handled by the HR portal).
- Webcam or screen recording during the test.
