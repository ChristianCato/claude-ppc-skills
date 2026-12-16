---
name: ppc-message-match
description: Check that recruitment ads and the pages they send people to say the same thing. Compares job title, pay, location, contract, hours and any promise in the ad ("apply in 2 minutes", "no experience needed") against the landing page headline, first screen and apply flow, then rewrites whichever side is wrong. Use when reviewing Google Ads, Meta, LinkedIn or job board campaigns, when Quality Score or landing page experience is "below average", or before launching new ads or pages.
---

# Message match

A candidate clicks "Warehouse Operative, £13.20 an hour, Daventry" and lands on "Join our fulfilment family". They have to work out whether this is the job they clicked. Many won't bother. Google also scores landing page experience partly on how closely the page matches the ad and keywords ([Google Ads Help](https://support.google.com/google-ads/answer/6238826)), so a mismatch costs you twice.

## How to use this skill

**What you need first:** every ad pointing at the page (headlines, descriptions, sitelinks, Meta and LinkedIn text) and the page URL. Claude doesn't log into ad accounts by itself, so these come from the person: pasted text, an exported CSV, screenshots, or a connected ad platform if one is set up. If something is missing, ask for it and say where to find it before starting; [`ppc-review`](../ppc-review/SKILL.md) section 1 lists where each export lives.

1. Collect every ad pointing at the page: headlines, descriptions, sitelinks, Meta primary text and headline, LinkedIn intro and headline, job board titles. Note the keywords or audiences too.
2. Open the final URL as the candidate would see it, on a phone. Read the first screen and then the apply flow.
3. Fill in the match table below for each ad (or ad group, if the ads are consistent).
4. Decide which side is wrong. Usually the page is vague and the ad is specific; fix the page. If the ad promises something the job doesn't offer, fix the ad.
5. Report in the output format.

---

## The match table

| Element | Ad says | Page says (first screen) | Match? |
| --- | --- | --- | --- |
| Job title | | | |
| Pay | | | |
| Location | | | |
| Contract / hours | | | |
| Employer | | | |
| Promise (speed, no CV, no experience, start date) | | | |
| Call to action | | | |

**Match** means the candidate would recognise it at a glance. Exact wording is best for the job title and pay. Paraphrase is fine for the rest if the facts are the same.

## Rules

- **Job title: the same words, same order.** If the ad says "Class 1 HGV Driver" the page H1 says "Class 1 HGV Driver", not "C+E Driver" or "LGV1 Driver". Pick the title candidates search (`ppc-job-ads`) and use it everywhere.
- **Pay: the same number and unit.** £13.20 an hour in the ad means £13.20 an hour on the page, above the fold. If the page shows an annual figure, show the hourly too. If the ad shows "up to £45,000", the page explains what gets you there.
- **Location: at least as specific as the ad.** The ad says Daventry, so the page can't say "Multiple UK sites". If one page serves several locations, use a dynamic location from the URL or keyword, or build a page per location.
- **Promises: the apply flow keeps them.** "Apply in 2 minutes" and then an account wall is a broken promise. "No CV needed" and then a required upload is worse. Walk the flow before writing the promise.
- **Dynamic keyword insertion and location insertion** must have defaults that still read correctly, and must never insert a job title the client doesn't hire for.
- **One ad group, one page.** If an ad group mixes "warehouse" and "forklift" keywords, split it, or the page can't match both.
- **Sitelinks and extensions count.** A sitelink saying "Night shifts £15.80" must land on a page that mentions the night rate.
- **Meta and LinkedIn creative counts.** An image of a lorry for an office job is a mismatch too.
- **Expired roles are the worst mismatch.** If the job has closed, the ad stops (`ppc-reliability`).

## Fixing it

- **Prefer fixing the page** when it's vaguer than the ad. Specific copy converts better and the ad was usually written from the job spec.
- **Fix the ad** when it overpromises: a pay figure that only applies to nights, a location the client has stopped hiring in, "immediate start" when onboarding takes three weeks.
- **Rewrite headlines as plain statements** of title, place and pay. "Class 1 HGV Driver in Leeds, £42,000" beats a slogan.
- Keep British spelling consistent across ad and page.

---

## Review output format

```
## Message match review: <campaign / ad group> → <URL>

| Element | Ad | Page | |
| --- | --- | --- | --- |
| Job title | Warehouse Operative | Fulfilment Associate II | ✗ |
| Pay | £13.20 an hour | Competitive salary | ✗ |
| Location | Daventry | Multiple UK sites | ✗ |
| Promise | Apply in 2 minutes | Account required | ✗ |

### Fixed
- [Title] H1 now "Warehouse Operative" (JobHero.tsx:9)
- [Pay] "£13.20 an hour, £15.80 on nights" added under H1 (JobHero.tsx:12)

### Ad changes to make
- Ad group "Forklift": split from "Warehouse" so each has its own page.

### Left as is (with reason)
- Employer name not shown: client confidential, page says "a national 3PL".
```
