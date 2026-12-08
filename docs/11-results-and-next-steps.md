# 11. Results, lessons and next steps

## Results

- **Live since 20 October 2026** and used for hiring, with the full flow tested end to end on the live site: application, test, scoring, report email, calendar invitation with Meet link, evaluation, offer, signing and deletion.
- **One place for hiring:** every application, file, test, interview, offer and email for a candidate on one page, with a timeline.
- **Screening before interviews:** shortlisted candidates take a scored aptitude test at a level that fits the role, with an integrity summary.
- **Online offers:** a manager signs first, the candidate accepts and signs on any device, and a fingerprinted PDF is emailed to both sides.
- **No new running costs:** runs on the existing hosting; AI scoring within a free daily allowance.
- **Owned by HR:** forms, emails, levels, questions, rules and letter text are all edited in the admin area, without a developer.

## Lessons

1. **Start with the real job.** A chat test that feels like messaging a guest says more about a guest experience hire than a multiple-choice quiz.
2. **Let the level set the standard, not the tool.** One engine, one question bank, eleven levels; difficulty comes from the level's instructions and weights.
3. **Use AI for judgement, not for content.** Reviewed questions with answer guides made scoring more consistent and kept AI use within a free tier.
4. **Be honest about what a browser can see.** Block what can be blocked, record what can be seen, show the evidence, and leave the decision to a person.
5. **Build general pieces when the second use is obvious.** Signing was built for any document, so the next document type is a configuration, not a project.
6. **Expect the hosting to surprise you.** A firewall rule and a mail routing setting caused the two hardest bugs; neither was in the application. Logs at every layer, and talking to the host, matter.
7. **Ship small and verify on live.** Seventeen releases in eight days were possible because each was small, hash-checked and verified.

## What to measure next

- Time from application to offer, per role.
- How test and interview scores relate to performance after probation.
- How often admins adjust AI scores, and in which areas.
- Questions that are too easy or too hard, from answer patterns.

## Possible next steps

- Appointment letters and other HR documents through the same signing system.
- Question bank growth from the Google Sheet, with per-question statistics.
- A shared view for hiring managers with read-only access.
- Reports on the hiring funnel per role and per source.
