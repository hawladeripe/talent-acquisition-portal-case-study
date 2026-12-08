# 8. Security, privacy and fairness

## Security

| Area | What we did |
| --- | --- |
| File layout | Only the web folder is public. Code, uploads and logs are outside it and also blocked by server rules. |
| Database | Prepared statements everywhere. |
| Output | Everything printed is escaped. |
| Headers | Strict Content Security Policy (scripts only from the site's own files), no framing, no sniffing, no referrer on private links, camera and microphone switched off, no caching or indexing of private pages. |
| Admin sign-in | Hashed passwords, minimum length rules, rate limits per IP address and per email, sessions that expire, one-time reset links stored only as hashes. |
| Forms | CSRF tokens on admin forms; signed form keys on private-link pages; honeypot field and minimum form time on public forms; rate limits on every public action. |
| Private links | Long random tokens, one purpose each, closed when no longer needed. |
| Uploads | Real file type checked from the content, random file names, served only to signed-in admins or the right private link, never executed. |
| Integrations | Requests to Google are signed, time-limited and single-use. Secrets are never shown again after saving and are hidden in the audit log. |
| Audit | Every admin action and settings change is logged with the admin and IP address. |

## Privacy

- Candidates are told how their data is used in a privacy notice and must tick it to apply.
- CVs, ID copies and signatures are stored outside the web root. The ID copy is never emailed.
- The AI receives only the test transcript and answer guides, not CVs or contact details.
- A candidate and everything about them (files, test, interviews, offers, signing records, upcoming calendar events) can be deleted for good on request.
- The blacklist is internal and never shown to candidates.
- Candidates receive emails only from a no-reply address that says so, with a real contact address for questions.

## Fairness

- Questions come from a reviewed bank, at a difficulty set by the role's level, so candidates for the same role are compared on equal terms.
- **Fresher** invitations never get questions that need industry experience.
- The AI scores against written answer guides and gives reasons and evidence for each score.
- Admins can change any AI score, with a note that stays on record.
- The integrity score is a summary of recorded events, shown with the full timeline, so a person can judge the context. No single event is treated as proof.
- Interview decisions need every interviewer's Yes.
- The rules of the test are shown to candidates before they start.
