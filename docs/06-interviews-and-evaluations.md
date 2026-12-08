# 6. Interviews and evaluations

Candidates are invited to a friendly **"discussion"**, not an "interview", to keep the tone relaxed for freshers.

## Booking

- One discussion from the candidate page, or many at once for a shortlist: one meeting each, back to back, with a chosen length and gap.
- Modes: Google Meet, phone, in person or another video link.
- The panel is picked from saved interviewers (name, designation, staff ID, email).

## Calendar invitations without OAuth in the portal

The portal does not store Google credentials. A small Google Apps Script, owned by the company Google account and deployed as a web app, creates, moves and cancels Calendar events with Meet links. The portal talks to it with signed, time-limited, single-use requests.

```mermaid
sequenceDiagram
    participant Admin
    participant Portal
    participant Script as Apps Script (company account)
    participant Cal as Google Calendar
    Admin->>Portal: Book discussion
    Portal->>Script: create_event (signed)
    Script->>Cal: Event with Meet link, guests, reminders
    Cal-->>Script: Event ID, Meet link
    Script-->>Portal: Event ID, Meet link
    Portal-->>Admin: Saved, invitations sent by Google
    Portal->>Portal: Email the candidate a private reply link
```

Guests cannot see each other's emails by default. Reminders go out 60 minutes and 10 minutes before.

## Candidate replies

The candidate's private link lets them:

- **Confirm** they will join;
- **Say they cannot join**, with a reason (the meeting is cancelled for everyone and admins are emailed);
- then **suggest up to three new times** in their own time zone.

Admins pick a new time or decline the request, and the candidate is told either way.

## Interviewer evaluation

Each interviewer gets a private link (no account) that shows the application and CV and a scorecard:

- 8 items, each marked out of 10: English communication, confidence, leadership and problem solving, professionalism, career goal alignment, crisis handling, technical ability, emotional intelligence (editable per vacancy);
- "Do you recommend this candidate? Yes / No";
- strengths, concerns and comments; drafts can be saved.

![Interviewer evaluation](../assets/screenshots/08-interviewer-evaluation.png)

**Pass rule:** a candidate passes only when every interviewer has submitted and every interviewer said Yes. The interview page shows marks per interviewer, the total out of 80 and a panel score out of 100. Roles can be sorted by best interview score, and the highest scorers get the offer.

![Interview results](../assets/screenshots/10-interview-results.png)

## Final evaluation

On the candidate page, the admin records their own view of the test and the interviews, a rating out of 5 and a decision. Everything is on the candidate's timeline.
