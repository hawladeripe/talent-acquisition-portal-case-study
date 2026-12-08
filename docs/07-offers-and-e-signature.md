# 7. Offers and e-signature

## Writing the offer

From the candidate page the admin fills in the position, department, employment type, job location, monthly salary and currency, probation, joining date, reply-by date and any other terms, and chooses which manager signs for the company. The letter text can be changed for one offer. The offer is a draft until it is sent, and the admin sees the letter exactly as the candidate will.

![Offer form](../assets/screenshots/11-offer-form.png)

## One signing system for any document

Instead of building signing into offers only, we built a **general signing system**: signatories (name, designation, email) are managed in settings, and any document type can be sent to one of them. Offer letters are the first document type; appointment letters or other documents can be added later and reuse the same emails, signing page and records.

```mermaid
sequenceDiagram
    participant Admin
    participant Portal
    participant Signatory
    participant Candidate
    Admin->>Portal: Send offer, choose signatory
    Portal->>Signatory: Email "Please sign" with private link
    Signatory->>Portal: Review, draw or upload signature, approve
    Note over Signatory,Portal: Or send it back with a note
    Portal->>Candidate: Email "Your offer" with private link
    Candidate->>Portal: Upload ID copy, WhatsApp number, sign, accept
    Portal->>Portal: Build signed PDF and fingerprint
    Portal->>Admin: Email with signed PDF
    Portal->>Candidate: Email with signed copy
```

Every request is recorded: who asked, who was asked, when it was opened, signed, sent back or cancelled, with IP address and browser. Sending again cancels the older link.

![Signatory signing page](../assets/screenshots/12-signatory-signing-page.png)

## The candidate's side

The candidate's page shows the full letter on the company letterhead and three answers:

- **Accept and sign:** choose the ID type, upload a copy (PDF, JPG or PNG), give a WhatsApp number, sign by drawing with a finger, mouse or pen, or upload a picture of a signature.
- **Ask for changes:** a salary they would accept and a note. The offer goes on hold; HR can revise it, keep it, or withdraw it.
- **Decline:** with an optional reason.

| | |
| --- | --- |
| ![Offer letter](../assets/screenshots/13-offer-letter-candidate.png) | ![Accept form](../assets/screenshots/13b-offer-accept-form.png) |

The link stops working when the reply date passes, when the offer is withdrawn, or when a newer offer replaces it.

## The signed PDF

On acceptance the portal builds a one-page US Legal PDF that mirrors the printed company pad:

- letterhead with logo, office address and a navy rule, then date and reference;
- the letter and a table of terms;
- the closing "Sincerely," with the manager's signature, name and designation;
- the **Acceptance** with only the candidate's signature;
- small signing details: who signed when and from which IP address, ID type, WhatsApp, and a **SHA-256 fingerprint** of the terms, the letter, both signers and both signature images.

Long letters are set slightly smaller in steps to stay on one page; if that is not enough, the letter flows onto more pages and a signature block is never split.

![Signed PDF](../assets/screenshots/17-signed-offer-pdf.png)

The PDF is emailed to HR and to the candidate. **The ID copy is never emailed**; only signed-in admins can open it.

![Offer in the admin area](../assets/screenshots/14-offer-admin.png)
