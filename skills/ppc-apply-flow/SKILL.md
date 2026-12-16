---
name: ppc-apply-flow
description: Review and fix a job application flow that paid traffic lands in, step by step. Covers the number of steps and fields, knock-out questions, CV upload on mobile, account walls, apply-with-LinkedIn or Indeed, the hand-off to the ATS (Workday, Greenhouse, iCIMS, Bullhorn and others) without losing the source or click ID, and finding where candidates drop out. Use when apply rates are low, when someone asks why clicks don't turn into applications, or when building or changing an application form.
---

# Apply flow

The landing page gets someone to press "Apply". The apply flow decides whether that press becomes an application. This is where most paid recruitment budget leaks, and it's usually the part nobody in marketing owns.

## How to use this skill

**What you need first:** the URL where the application starts, and the funnel numbers from GA4 (visits, apply starts, each step, completes) if there are any. Claude doesn't log into ad accounts by itself, so these come from the person: pasted text, an exported CSV, screenshots, or a connected ad platform if one is set up. If something is missing, ask for it and say where to find it before starting; [`ppc-review`](../ppc-review/SKILL.md) section 1 lists where each export lives.

1. Walk the whole flow yourself on a phone (or at 390px wide), from the ad click to the confirmation screen. Note every screen, field, redirect and domain change.
2. Get the funnel numbers if they exist: landing page visits, apply starts, each step, completes. `ppc-tracking` covers how to get them if they don't.
3. Go through the sections below. Note each problem with its step number.
4. Fix what you can in code. List the rest with who owns it (client, ATS admin, agency).
5. Report in the output format at the end.

---

## 1. Map the steps

Write the flow down as a numbered list before judging it:

```
1. Landing page (careers.example.co.uk)        apply button
2. Redirect → example.wd3.myworkdayjobs.com    job page again (!)
3. "Create account": email, password x2        account wall
4. Upload CV / autofill                         file picker
5. Personal details: 14 fields
6. Screening questions: 9
7. Equal opportunities: 6 (optional)
8. Review and submit
9. Confirmation (no next steps)
```

Then count: screens, required fields, domain changes, and the time it takes you. Appcast's 2025 data puts the median at 6 to 8 minutes for most job groups ([2026 benchmark report](https://info.appcast.io/hubfs/Whitepaper/Final%20Content%20PDFs/Whitepapers/%5BWhitepaper%5D%202026%20Recruitment%20Marketing%20Benchmark%20Report.pdf)). For hourly and shift roles, aim well under that.

## 2. Fields and steps

- **Ask for contact details first, everything else later.** Name, phone, email, and the knock-out questions that end an application (right to work in the UK, licence held, willing to work nights). Save the record at that point so a drop-out after step one is still a lead someone can call.
- **Cut every field the recruiter doesn't use at shortlisting.** Ask who reads each answer. National Insurance number, full address history, references and "why do you want this job" essays belong after an interview offer.
- **Screening questions: as few as possible.** An older Appcast study (reported by SHRM, [2016](https://shrm.org/topics-tools/news/technology/study-job-seekers-abandon-online-job-applications)) found completion fell by almost half at 50+ questions compared with 25 or fewer. In 2026, 46% of job seekers in an Indeed survey said they'd abandoned an application because it was tedious ([via Staffing Industry Analysts](https://www.staffingindustry.com/news/global-daily-news/nearly-half-abandon-applications-due-to-tedious-processes)).
- **One column, labels above fields, no placeholder-as-label** ([Baymard](https://baymard.com/blog/avoid-multi-column-forms)).
- **Use the right input types and `autocomplete`**: `name`, `email`, `tel`, `postal-code`, `type="email"`, `type="tel"`, so phones offer autofill and the right keyboard ([web.dev](https://web.dev/articles/payment-and-address-form-best-practices)).
- **Validate when a field is finished, not while typing**, and again on submit ([Baymard](https://baymard.com/blog/inline-form-validation)). Error messages say how to fix it.
- **Show progress** on multi-step flows ("Step 2 of 4") and let people go back without losing answers.
- **Equal opportunities monitoring is optional and says so**, and sits after the application is saved.

## 3. The account wall

Forcing "create an account with a password" before the first submit is the single most expensive step in most ATS flows. Options, best first:

1. Turn off required account creation for external applicants (most ATSs allow a guest apply or "apply without an account"; check with the ATS admin).
2. Put a short form on the landing page that creates the candidate in the ATS by API or email parsing, then invite them to complete the profile later.
3. If the account has to stay: email-link sign-in or social sign-in instead of a password, and ask for it after the CV step, not before.

## 4. CV upload on a phone

- **Make the CV optional** for hourly, shift and frontline roles. Appcast advises against asking for a CV that candidates won't have on their phone (same 2026 report).
- If it's required: accept PDF, DOC, DOCX, images and common phone formats; allow the system file picker (which reaches iCloud Drive, Google Drive and OneDrive on most phones); give a "send it later by email" route.
- **Don't make CV parsing a gate.** If the parser fails, let them type or skip.
- **Apply with LinkedIn or Indeed** where the ATS supports it. LinkedIn's Apply Connect sends the application to the ATS without leaving LinkedIn (needs LinkedIn Recruiter, [Microsoft Learn](https://learn.microsoft.com/en-us/linkedin/talent/apply-connect)). Indeed Apply syncs into a few hundred ATSs ([Indeed](https://www.indeed.com/hire/ats-integration)).

## 5. The hand-off to the ATS

This is where the source and the ad click ID get lost, which breaks bidding and reporting.

- [ ] **Keep the click ID.** Redirects must carry `gclid` (and `gbraid`, `wbraid`) through as top-level query parameters. Google has a page on exactly this problem ([Google Ads Help](https://support.google.com/google-ads/answer/15629968)).
- [ ] **Pass the source in the ATS's own format.** Greenhouse uses `gh_src` (embedded boards also need `gh_jid`) and warns that redirects can drop it ([Greenhouse](https://support.greenhouse.io/hc/en-us/articles/216904366-Job-board-tracking-links-overview)). iCIMS uses `iis` and `iisn` ([iCIMS](https://community.icims.com/articles/Knowledge/Creating-Links-to-Auto-Fill-Candidate-Source-Fields)). Workday uses a source ID set up under "Recruiting Sources for Auto-Tracking" ([Workday](https://doc.workday.com/admin-guide/en-us/human-capital-management/recruiting/candidates/prospect-and-candidate-management/hrr1563791964541.html)). For Bullhorn and others, check with the ATS admin; don't guess the parameter name.
- [ ] **Store the click ID and UTMs against the candidate record** (hidden fields or a custom field), so hires can be imported back to the ad platforms later. See `ppc-tracking`.
- [ ] **Cross-domain measurement** if the ATS is on another domain and lets you add your tag. Otherwise, fire the "apply submit" conversion from the ATS's confirmation page or from a server-side callback.
- [ ] **No duplicate job page.** If the ATS shows the job description again before the form, link to the form directly.

## 6. Confirmation and after

- The confirmation screen says what happens next and when ("A recruiter will call you from 0113 … within two working days").
- A confirmation email or SMS goes out straight away, from a named person where possible.
- Follow-up timing is covered in `ppc-candidate-journey`.

## 7. Finding the drop-off

- Measure each step as its own event (`form_start`, step views, `generate_lead` on submit). A single "application complete" conversion tells you nothing about where people leave.
- Compare mobile and desktop separately. A step that's fine on desktop and terrible on a phone is almost always a file upload, a date picker or a tiny tap target.
- The biggest relative drop is the first fix, even if a later step looks worse in absolute numbers.

---

## Review output format

```
## Apply flow review: <role / client> (<entry URL>)

Steps: 9 screens, 31 required fields, 2 domains, 11 min on a phone
Biggest drop: step 3, account creation (160 → 53, −67%)

### Fixed
- [Fields] Removed NI number and address history from step 5 (ApplyForm.tsx:88)
- [Hand-off] gclid and UTMs now passed to Workday redirect (redirect.ts:21)

### Needs the ATS admin
- Turn on guest apply for external candidates (Workday: career site settings).
- Add custom field "gclid" to the candidate record.

### Worth considering
- Short form on the landing page, then complete-your-profile email.
```
