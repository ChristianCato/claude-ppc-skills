---
name: ppc-job-ads
description: Write and review job titles and job ad copy for paid channels: Google Ads search (RSA), Performance Max, Demand Gen, Meta, LinkedIn, Indeed and Google for Jobs. Covers searchable titles vs internal titles, pay in the ad, platform character limits, employment ad targeting rules, and the words that cost clicks. Use when writing or checking recruitment ad copy, choosing a job title for advertising, building RSA assets for a role, or checking copy fits a platform's limits.
---

# Job titles and job ad copy

Candidates search for the job they want using the words they know. They don't search for "Customer Happiness Hero" or "Logistics Operative Level 2". The title decides whether the ad shows and whether anyone clicks; the rest of the copy decides whether the right people click.

## How to use this skill

**What you need first:** for writing, the job spec: internal title, pay, location, hours and any client wording rules; for reviewing, the current ads as well. Claude doesn't log into ad accounts by itself, so these come from the person: pasted text, an exported CSV, screenshots, or a connected ad platform if one is set up. If something is missing, ask for it and say where to find it before starting; [`ppc-review`](../ppc-review/SKILL.md) section 1 lists where each export lives.

**Writing:** get the job spec, pay, location, hours, the internal title and any client wording rules. Pick the title (section 1), then write to the platform limits (section 3).
**Reviewing:** read every ad and job posting for the role. Check them against sections 1 to 4, count characters, and rewrite what fails.

Report in the output format at the end.

---

## 1. The title

- **Use the title candidates search.** Check Google Keyword Planner and search the job boards for the candidate's phrase. "Class 1 HGV Driver" beats "LGV Cat C+E Operative" in most UK markets; "Staff Nurse" beats "Band 5 Practitioner" for most searches, but keep "Band 5" because nurses filter by it.
- **One job, one title.** Not "Warehouse Operative / Picker / Packer / Forklift". Split those into separate ads and pages.
- **Seniority only if it's real and searched**: "Senior", "Lead", "Trainee", "Apprentice". Drop internal grades and levels.
- **No internal codes, team names or site codes** in the title. Google's job posting guidance says the title is the job name only, with no codes, addresses, dates, salaries or company names ([Google Search Central](https://developers.google.com/search/docs/appearance/structured-data/job-posting)).
- **No caps lock, emoji or "!!!"**. Indeed rejects promotional titles such as "APPLY NOW!!!" ([Indeed UK](https://uk.indeed.com/hire/resources/howtohub/indeeds-job-posting-rules-and-policies-for-employers)).
- **Keep the internal title in the description** if the candidate will see it later (offer letter, ATS). "You'll be employed as a Logistics Operative Level 2" stops confusion at offer stage.

## 2. Pay and the facts

- **Show pay.** In the UK, Indeed Hiring Lab put postings with pay at about 58% in mid-2026 ([Hiring Lab](https://www.hiringlab.org/uk/blog/2026/05/07/full-salary-transparency-in-europe-is-still-a-distant-prospect/)), so showing it is still a way to stand out. Indeed's own posting rules ask for pay in every post and rule out "competitive pay" (same Indeed link).
- **The law is moving.** On 5 November 2026 the UK government said it will legislate to require pay information in job adverts ([GOV.UK](https://www.gov.uk/government/news/new-say-what-you-pay-law-to-help-young-people-into-work)); scope and dates aren't set yet. EU member states had to bring in the Pay Transparency Directive by 7 June 2026, which needs the pay range before interview. Check the current position before advising a client either way.
- **Write pay the way the candidate thinks about it**: hourly for hourly roles, annual for salaried ones, with "up to" explained.
- **Location** as a real town or postcode area. Indeed bans "location blasting", the same job posted in many places it isn't based (same Indeed link).
- **Hours, shifts and contract** in the first two lines of any long-form ad.

## 3. Platform limits

Check limits against the source before a launch; platforms change them.

| Platform | Field | Limit | Source |
| --- | --- | --- | --- |
| Google RSA | Headline | 30 chars, 3 to 15 of them | [Google Ads Help](https://support.google.com/google-ads/answer/7684791) |
| Google RSA | Description | 90 chars, 2 to 4 | same |
| Google RSA | Display path | 2 × 15 chars | same |
| Performance Max | Headline / long headline / description | 30 / 90 / 90; business name 25 | [Google Ads Help](https://support.google.com/google-ads/answer/17091269) |
| Demand Gen | Headline / description | 40 (at least one ≤30) / 90 | [Google Ads Help](https://support.google.com/google-ads/answer/17091672) |
| Meta feed | Primary text / headline | 50 to 150 / 27 recommended | [Meta Ads Guide](https://www.facebook.com/business/ads-guide/update/image/facebook-feed) |
| LinkedIn single image | Intro text / headline | about 150 recommended (3,000 max) / 70 recommended (200 max) | [LinkedIn Help](https://www.linkedin.com/help/lms/answer/a426534) |
| Google for Jobs | `title` | Job name only | [Google Search Central](https://developers.google.com/search/docs/appearance/structured-data/job-posting) |

CJK characters count double in Google Ads. Count after dynamic insertion, not before.

**RSA assets for a role.** Of the 15 headlines, make sure at least: two contain the exact job title, two contain the pay, two the location, one the contract or shift, and one a real differentiator (weekly pay, home every night, free parking). Pin the job title to position 1 only if testing shows unpinned ads drift to weaker combinations.

## 4. Copy rules

- **Say who it's for and what they get.** "Home every night. Class 1 drivers, £42,000, Leeds depot."
- **Cut generic claims**: "exciting opportunity", "fast-paced environment", "competitive salary", "join our family", "rockstar", "ninja". They take characters and say nothing.
- **Call to action that matches the flow**: "Apply in 2 minutes" only if it takes 2 minutes (`ppc-message-match`).
- **Plain words, British spelling** unless the client's market isn't the UK.
- **Inclusive wording.** Avoid gendered terms and age-coded phrases ("young, energetic team", "digital native").

## 5. Targeting rules that affect copy and setup

- **Meta: Employment special ad category** is mandatory for ads reaching the US, Canada and Europe. Age is fixed at 18 to 65+, no gender choice, no postcode targeting or lookalikes, and in Europe a location radius of at least 15 km ([Meta for Developers](https://developers.facebook.com/docs/marketing-api/audiences/special-ad-category)). Meta doesn't spell out whether "Europe" includes the UK; treat it as if it does.
- **Google** restricts employment ads served in the US and Canada (no age, gender, parental status, marital status or ZIP targeting) ([Google Ads policy](https://support.google.com/adspolicy/answer/16700442)). There's no equivalent Google rule for the UK at the time of writing.
- Copy can't target either: "recent graduates only" or "young team" can be age discrimination under the Equality Act 2010 regardless of platform rules.

---

## Review output format

```
## Job ad review: <role>, <location>

### Title
- Internal: "Logistics Operative Level 2 (C+E)"
- Use: "Class 1 HGV Driver" (Keyword Planner: higher volume in Leeds; matches Indeed titles)

### Fixed
- [Limit] RSA headline 4 was 34 chars → "Class 1 HGV Driver, £42k" (24)
- [Pay] Added pay to headlines 5 and 6
- [Copy] Removed "exciting opportunity" from description 2

### Checks
- RSA: 15 headlines, all ≤30; 4 descriptions, all ≤90
- Meta: Employment category set; radius 25 km

### Worth considering
- Separate ad group for night shifts with the £15.80 rate in the headline.
```
