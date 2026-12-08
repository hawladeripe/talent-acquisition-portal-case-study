# 5. AI scoring and the question bank

## Why a question bank, not AI-written questions

The first version let the AI write each question live. We moved to a reviewed question bank because:

- **Fairness:** candidates for the same role get questions of the same known difficulty.
- **Quality control:** HR can read, edit or switch off every question.
- **Cost and speed:** no AI call between questions, so the next question appears at once and the free AI allowance is saved for scoring.
- **Better scoring:** every question carries an **answer guide** (never shown to candidates) that tells the scorer what a good answer looks like.

Live AI questions are still available as an option, with the bank as a backup.

## The bank

- Started with 208 questions and typing passages, written for freshers: no industry background needed, and any calculation can be done in the head.
- Each question has an area, a level (Fresher or Skilled), the question, the answer guide, on/off, and a count of how often it was asked.
- Admins can filter, edit, switch off, change many at once, import from CSV or pasted spreadsheet rows, and export.

![Question bank](../assets/screenshots/16-question-vault.png)

### Keeping questions in Google Sheets

HR wanted to add questions every day in a spreadsheet. The portal links to a private Google Sheet through a small Apps Script:

```mermaid
sequenceDiagram
    participant HR
    participant Sheet as Google Sheet
    participant Portal
    HR->>Sheet: Add rows (ID empty)
    HR->>Portal: Press "Sync from sheet"
    Portal->>Sheet: Read all rows (signed request)
    Portal-->>HR: Preview: new, changed, switched off, problems
    HR->>Portal: Apply changes
    Portal->>Portal: Save to the bank
    Portal->>Sheet: Write back new IDs and usage counts
```

Safety rules: nothing is saved if the sheet changed after the preview, and switching off many questions at once needs an extra confirmation. Deleting a row only switches a question off; tests that used it keep their own copy.

## Scoring

When a test ends, the AI receives:

- the scoring instructions, with the company, the role, the level's standard and whether the candidate was invited as a fresher or as experienced;
- the full transcript, each question tagged with its area and its answer guide, and each answer with its timing and typing data.

It returns structured JSON: a score from 0 to 100 and a short reason with evidence for each area, an estimated English level (CEFR), a tentative personality impression, strengths, concerns, notes on authenticity, a summary and a recommendation (advance, consider, do not advance). Typing is scored by the portal itself from measured speed and accuracy.

The **overall score** is the weighted average of the area scores. An admin can **adjust any area score with a note**, and the overall score is recalculated. The report shows which model actually scored the test.

![Scored report](../assets/screenshots/09-aptitude-test-report.png)

## Running AI for free

The company did not want a paid AI subscription for this. Scoring runs on **Cloudflare Workers AI**, which has a free daily allowance:

- One test uses roughly 300 to 600 of the 10,000 free daily "neurons", so about 15 to 30 tests a day are free.
- The portal estimates usage per call and shows today's total in settings.
- Models are tried in order until one returns valid JSON. If a model is not available, it is skipped for 12 hours.
- When the allowance is used up or the service is busy, tests **wait without losing an attempt** and are scored automatically after the daily reset.
- OpenAI or Anthropic can be switched on instead in settings, with a model list per level group.

## Guardrails

- The AI only scores; it never decides. Every hiring step is taken by a person.
- The AI receives the test transcript and the answer guides. It does not receive the CV, email address, phone number or ID documents.
- The personality impression is labelled as tentative, not a psychological test.
- If scoring fails three times, the report is still sent with the transcript and analytics, without AI scores.
