# 10. Challenges and how we solved them

## 1. A firewall blocked a candidate's acceptance

**What happened.** A candidate opened his offer, drew his signature and pressed "Accept", but the page failed every time, on two different networks. The portal's logs showed nothing: the request never reached the application.

**Finding.** The host's web application firewall rejected the large form post (signature image and ID copy sent together with the answers) with "406 Not Acceptable". The exact rule could not be reproduced with test files of many sizes and types.

**Fix (version 2.6).** We changed how the page sends files, so it no longer depends on that rule:

- the ID copy and the signature are uploaded **on their own first**, as plain file bodies, with a progress bar;
- large phone photos are made smaller in the browser before upload;
- the final form carries only short answers and references to the uploaded files;
- phone numbers typed with Bangla or Arabic digits are converted to plain digits;
- if the firewall still refuses something, the candidate sees a clear message instead of an error page.

The same change went to the signatory's signing page. Without JavaScript the old method still works.

## 2. Signing emails to the company domain never arrived

**What happened.** Signing requests to managers' company addresses were "sent" but never received.

**Finding.** The hosting server treated the company's main email domain as local, so it delivered those emails to a mailbox on the server instead of the real mail provider.

**Fix.** We changed the mail routing for that one domain to "remote", leaving the other domains alone. The first email after the change was briefly delayed by the provider's greylisting, then delivered.

## 3. Free AI with a hard daily limit

**Challenge.** No budget for a paid AI API.

**Solution.** Cloudflare Workers AI's free daily allowance, plus:

- a question bank so the AI is used only for scoring, not for every question;
- an estimate of usage per call and a daily counter in settings;
- a list of models tried in order, with unavailable models skipped for 12 hours;
- tests that **wait** when the allowance is used up and are scored automatically after the reset, without losing an attempt.

## 4. Questions in a spreadsheet, safely

**Challenge.** HR wanted to add questions every day in Google Sheets, but a stray deleted row must not wipe out the bank.

**Solution.** A preview before every sync, a check that the sheet has not changed since the preview, an extra confirmation when many questions would be switched off, and "switch off" instead of delete. Pairing the sheet with the portal exchanges the secret automatically, so nobody copies keys by hand.

## 5. Google permissions in a browser with several accounts

**What happened.** Approving the Apps Script's permissions failed with "file can't be opened".

**Finding.** Google's consent screen picks the first account signed in to Chrome, not the one that owns the script.

**Fix.** Approve script permissions in a Chrome Guest window signed in only as the company account. This is now part of the setup notes.

## 6. A one-page legal letter that also prints from the browser

**Challenge.** The signed letter had to fit one US Legal page with the letterhead, the terms, two signature blocks and the signing details, both as a PDF and when printed from the browser.

**Solution.** The PDF is set in steps from 100 down to 70 percent until it fits, and falls back to several pages at normal size without splitting a signature block. For the browser, dedicated print rules use a named Legal page and remove the site's padding, so the letter prints on one page without a blank first page.

## 7. Shared hosting with no background workers

**Challenge.** Scoring takes time, and shared hosting has no queue.

**Solution.** Scoring starts right after the candidate's last response is sent (the response is finished first, so the candidate does not wait), and a 5-minute cron job catches anything left. Database locks stop two processes scoring the same test.
