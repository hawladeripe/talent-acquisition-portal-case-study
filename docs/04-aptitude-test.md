# 4. The aptitude test

The aptitude test is the heart of the portal. It replaces a long screening call with a timed written chat that every shortlisted candidate takes on their own computer.

![Before starting](../assets/screenshots/04-aptitude-test-start.png)

## Design choices

| Choice | Why |
| --- | --- |
| A chat, not a form | Feels like messaging a guest, which is the actual job; one question at a time keeps focus |
| The bot never runs out | However fast the candidate answers, another question comes, so speed and depth both show |
| The server owns the clock | Reloading, changing the computer clock or closing the tab cannot add time |
| Computer only | Typing speed and writing quality are part of the job; phones are refused and the attempt is recorded |
| One link, one window, one attempt | The link works only within its time window and only once |
| Difficulty by position level | The same engine tests a part-time student and a director to a different standard |

![The test chat](../assets/screenshots/05-aptitude-test-chat.png)

## Position levels

Every vacancy has a level from 0 to 10. Levels are grouped, and each group sets the difficulty, the focus of the questions, the scoring standard, the default length and the weight of each skill area.

| Group | Levels | Difficulty | Default length |
| --- | --- | --- | --- |
| Students / part time | 0 | Foundation | 20 minutes |
| Executives | 1 to 3 | Standard | 30 minutes |
| Mid management | 4 to 6 | Advanced | 40 minutes |
| Director level | 7 to 10 | Expert and strategic | 45 minutes |

Within a group, the lowest level is the easier end and the highest level the harder end. The level is saved with each invitation, so changing a vacancy later does not change tests already sent.

## Skill areas

Analytical ability, decision making, reasoning, English communication, personality and work style, ethics and integrity, professionalism, and typing speed. Each area can be switched on or off and weighted per level group, per vacancy and per invitation. Candidates can be invited as **Fresher** (only questions that need no industry knowledge) or **Skilled**.

## How the next question is chosen

```mermaid
flowchart TD
    A[Candidate sends an answer] --> B{Typing check due?}
    B -- yes --> T[Show a typing passage]
    B -- no --> C[Pick the area furthest behind its weight]
    C --> D{Question from the bank for this area and level?}
    D -- yes --> E[Least-used unasked question, chosen at random]
    D -- no --> F[Try other areas, then general questions]
    E --> G[Send question]
    F --> G
    T --> G
```

This keeps the mix close to the weights, never repeats a question in one test, and spreads use across the whole bank so that no single question becomes well known.

## Typing

The candidate retypes short passages shown in the chat. The portal measures accuracy by comparing letters, gross and net words per minute, and compares the result with the level's target. Typing rhythm is also measured on every normal answer.

## Integrity

Browsers cannot see everything, so the test does two things:

1. **Blocks** what it can: copy, paste, cut, drag and drop, right-click, spell-check and auto-correct, print and developer shortcuts.
2. **Records** what it can see, with times: attempts to paste or copy, leaving the window or tab and for how long, writing tools found in the page, text appearing without typing, a second tab, reloads, a change of browser or device, and attempts from a phone.

Each kind of event lowers an integrity score from 100, with a cap per kind, and the admin sees the full timeline next to the transcript. The rules are visible to candidates before they start, and admins can tune the rules without code.

![Integrity and analytics](../assets/screenshots/09b-aptitude-test-integrity.png)

The test does not use webcam or screen recording. It is open about its limits: candidates are told that browsers cannot stop a phone camera, and the report never treats one signal as proof.

## When time runs out

Whatever is in the answer box is submitted, the link closes, and scoring starts. If a candidate closes the browser, cron closes the test at its deadline.
