---
name: ppc-candidate-journey
description: Map and review the whole paid recruitment journey, from ad to landing page to application to ATS to recruiter follow-up and back to remarketing, and find where candidates drop out. Covers the stages and what to measure at each, response times, SMS and email follow-up, remarketing to people who started and didn't finish, employment ad audience rules on Google and Meta, and audience durations. Use when someone asks why spend isn't turning into hires, when planning a recruitment campaign end to end, or when the marketing and recruitment teams disagree about lead quality.
---

# Candidate journey

PPC reporting usually stops at "application submitted". The client cares about hires. In between there's an ATS, a recruiter with 200 applications, and a candidate who applied to four other jobs the same evening. This skill looks at the whole chain, so the fix goes where the loss is.

The other skills cover each stage in detail: `ppc-job-ads` (the ad), `ppc-message-match` and `ppc-landing-page` (the page), `ppc-apply-flow` (the application), `ppc-tracking` (measuring it), `ppc-reliability` (keeping it working). Use this one first to find which of them you need.

## How to use this skill

**What you need first:** numbers for each stage for one role or role family and date range: clicks and spend from the ad platforms, visits and apply starts from GA4, and applications, interviews and hires from the ATS. Claude doesn't log into ad accounts by itself, so these come from the person: pasted text, an exported CSV, screenshots, or a connected ad platform if one is set up. If something is missing, ask for it and say where to find it before starting; [`ppc-review`](../ppc-review/SKILL.md) section 1 lists where each export lives.

1. Draw the journey for one role, with real numbers where you have them (section 1).
2. Find the biggest relative drop. That's where to look first.
3. Check the stages after "submitted" (section 3); that's where agencies usually have no visibility and the most to gain.
4. Plan remarketing last, within the rules (section 4).
5. Report in the output format.

---

## 1. The stages and what to measure

| Stage | Measure | Where from |
| --- | --- | --- |
| Ad | impressions, clicks, CTR, cost | ad platforms |
| Landing page | sessions, apply clicks | GA4 |
| Apply start | `form_start` | GA4 |
| Apply submitted | `generate_lead` | GA4, Google Ads |
| Reviewed by recruiter | status change | ATS |
| Contacted | first call, SMS or email | ATS or CRM |
| Interviewed | status | ATS, imported offline |
| Offered, started | status | ATS, imported offline |

Get cost per stage, not just cost per application. Cost per interview is the number that settles arguments about lead quality.

As a benchmark for the click-to-apply step, Appcast's median apply rate for 2025 was 5.19% of clicks, for traditional (non-easy-apply) flows ([Appcast 2026 benchmark report](https://info.appcast.io/hubfs/Whitepaper/Final%20Content%20PDFs/Whitepapers/%5BWhitepaper%5D%202026%20Recruitment%20Marketing%20Benchmark%20Report.pdf)). It varies a lot by job type; compare against the account's own history first.

## 2. Where candidates drop out

Check each one. They're in journey order.

- **Ad → page:** the page doesn't match the ad (title, pay, location), or loads slowly. `ppc-message-match`, `ppc-speed`.
- **Page → apply start:** no pay, button below the fold, too many exits. `ppc-landing-page`.
- **Apply start → submitted:** account wall, CV upload on a phone, too many questions. `ppc-apply-flow`.
- **Submitted → contacted:** nobody calls. This is often the biggest loss and the one marketing never sees.
- **Contacted → interviewed:** interview slots too far out, or the candidate took another job first.

## 3. After they apply

- **Reply fast.** CareerPlug found applicants expect to hear back within a few days and would prefer 24 hours ([CareerPlug, 2023](https://www.careerplug.com/applicant-expectations-report/)). For hourly and shift roles, aim for the same working day; those candidates are usually applying to several jobs at once.
- **Send an instant confirmation** by email and, if the candidate gave a mobile number and consent, SMS. In the same research, 68% of recent job seekers had been contacted by text and 84% of them found it positive (same CareerPlug link).
- **Let them book the interview themselves** from the confirmation message where the client's process allows it.
- **Close the loop with everyone.** In Talent Board's 2024 benchmark, 29% of North American candidates still hadn't heard back one to two months after applying ([ERE](https://ere.net/articles/12-key-takeaways-from-the-2024-candidate-experience-benchmark-research)). Silence damages the employer brand that the next campaign depends on.
- **Agree a response-time target with the client** and report on it next to cost per application. If applications sit untouched for a week, more budget won't help.

## 4. Remarketing, within the rules

Remarketing should bring back people who showed intent and didn't finish. It can't fix a broken step; fix that first.

- **Audiences worth building:** started the application but didn't submit; viewed two or more job pages; viewed a job that has now closed (show them similar roles).
- **Exclude people who've applied** to that role (and recent hires, if the ATS can send a list) so you don't pay to advertise a job to someone who already applied for it.
- **Keep windows short** for most roles: 7 to 30 days. GA4 audiences default to 30 days and allow up to 540 ([GA4 Help](https://support.google.com/analytics/answer/9267572)); Google Ads data segments and Customer Match also cap at 540 days ([Google Ads Help](https://support.google.com/google-ads/answer/2472738)).
- **Meta:** employment ads reaching the US, Canada or Europe must run in the Employment special ad category: age fixed at 18 to 65+, no gender choice, no lookalikes, no postcode targeting, location radius at least 15 km in Europe ([Meta for Developers](https://developers.facebook.com/docs/marketing-api/audiences/special-ad-category)). Custom audiences such as site visitors are still allowed. Special Ad Audiences (the old lookalike replacement) were withdrawn in August 2022 ([Meta](https://developers.facebook.com/blog/post/2022/08/15/updating-special-ad-audiences-for-housing-employment-and-credit-advertisers/)).
- **Google:** employment ads in the US and Canada can't be targeted by age, gender, parental status, marital status or ZIP code ([Google Ads policy](https://support.google.com/adspolicy/answer/16700442)). No equivalent Google rule applies in the UK at the time of writing, but the Equality Act 2010 still does: don't build audiences that exclude a protected group.
- **Consent:** remarketing needs `ad_personalization` consent (`ppc-tracking`). Audiences from UK and EEA visitors who declined won't fill.

## 5. Closing the loop to the ad platforms

- Import interviews and hires back into Google Ads, Meta and LinkedIn (`ppc-tracking`, section 5), so bidding learns which clicks become hires, not just which become applications.
- Review cost per interview by campaign monthly with the recruitment team. It's the meeting where most budget decisions should be made.

---

## Review output format

```
## Candidate journey review: <client / role family> (<date range>)

| Stage | Count | Rate | Cost each |
| --- | --- | --- | --- |
| Clicks | 4,200 | | £1.90 |
| Apply starts | 760 | 18% | £10.50 |
| Submitted | 210 | 28% | £38.00 |
| Contacted within 48h | 64 | 30% | £124.70 |
| Interviewed | 41 | 64% | £194.60 |

Biggest loss: submitted → contacted (70% never contacted within 48h)

### Fixes, in order
1. Instant SMS confirmation with booking link (client recruitment team)
2. Account wall removed from apply flow (see ppc-apply-flow review)
3. Remarketing: apply starters, 14 days, exclude submitted

### Needs the client
- Agree same-day contact target for hourly roles; report weekly.
```
