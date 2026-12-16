---
name: ppc-review
description: Run every Claude PPC skill over a recruitment campaign in the right order, score each area out of 100 before and after fixing, and produce one combined report plus a shareable HTML report card. Covers the candidate journey, landing pages, the apply flow, message match between ads and pages, job ad copy, conversion tracking, wasted spend and page speed. Use when asked to audit a recruitment account or campaign, review "everything after the click", get a campaign ready for spend, report to a client or manager, or when the user types /ppc-review.
---

# PPC review

One command for "is this campaign set up to turn clicks into applications, and can we prove it?". It gathers the ads, pages and numbers, runs each PPC skill in order, fixes what it can, scores each area before and after, and writes a report card you can send to a client or a manager.

Be clear about what it proves. A review shows what was checked on a given date, with the ads, pages and data it was given. It doesn't forecast results, and it can't see anything it wasn't given access to. Never promise a cost per application or a number of hires.

## 1. Gather the inputs first

The skills don't log into ad accounts on their own. They work from what you give them, so collect this before scoring. Ask for whatever is missing, say why it's needed, and say how to get it. If something can't be had, carry on and mark the checks that needed it `manual`.

| Input | Used by | How to get it |
| --- | --- | --- |
| The ads: headlines, descriptions, final URLs, sitelinks | message-match, job-ads, reliability | Google Ads › Ads › Download as CSV, or a Google Ads Editor export. Meta Ads Manager › Export. LinkedIn Campaign Manager › Export. Pasting the text or a screenshot of the ad preview works for a few ads. If an ad platform is connected to Claude (an MCP connector), read them from there. |
| Landing page URLs, or the site's code | landing-page, apply-flow, message-match, speed | The final URLs from the ads export, or the repo if the agency builds the pages |
| The roles: title, pay, location, hours, live or closed | job-ads, reliability | The job spec, the ATS, or the job feed URL (the XML or JSON feed the careers site publishes) |
| Spend and results by campaign and landing page, last 30 to 90 days | journey, reliability, speed | Google Ads › Campaigns and › Landing pages reports as CSV; the same from Meta and LinkedIn |
| Tracking access, or screenshots | tracking | Read access to GTM, GA4 and Google Ads conversions; or screenshots of the tags, triggers and conversion actions |
| What happens after the apply | journey, tracking | ATS stage counts (applied, screened, interviewed, hired) for the same roles and dates, and how fast recruiters call back |

Never ask for passwords. Ask for an export, a screenshot or read-only access the owner grants themselves. Don't put candidates' personal data in the report: use counts.

## 2. How to run it

1. **Gather** the inputs in section 1, and note what's missing.
2. **Score before changing anything.** Go through each area, list findings with where they are (URL, ad, file and line, or a screenshot) and severity, and score using section 3.
3. **Run the skills in this order,** fixing as you go. Earlier passes change what later ones see:
   1. `ppc-candidate-journey`: draws the journey with real numbers and shows where the biggest drop is
   2. `ppc-reliability`: stops spend that can't produce an application, before anything else
   3. `ppc-message-match`: the ad and the page say the same thing
   4. `ppc-landing-page`: the page converts
   5. `ppc-apply-flow`: the form and the hand-off to the ATS
   6. `ppc-job-ads`: titles and copy, now the pages they point to are right
   7. `ppc-speed`
   8. `ppc-tracking`: last, so it checks the final pages and flow, and the next review has numbers to compare
4. **Score again** the same way. Speed needs 28 days of field data to move, so re-check it in the lab and say the field result is due later.
5. **Write the report** in chat (format at the end), **and the HTML report card** (section 5).
6. **Save the scores to history** (section 6).

If the owner only wants a score, do steps 1 and 2, then 5 and 6, and fill only the `after` scores.

## What "safe fix" means here

Fix without asking:
- Landing page and form code the agency owns: copy that matches the ad, pay and location on the first screen, a shorter form, tracking events.
- New ad copy and titles, written as drafts for someone to load. Don't change live ads, budgets or bids yourself, even through a connector, unless the owner asks in chat.

Ask first, and list under "Needs the client or the ATS":
- Anything on the client's site, the ATS or an ad account the agency doesn't control.
- Pausing ads, changing budgets or bid strategies, or switching conversion goals.
- Anything that changes what candidates are asked or told, beyond matching the ad.

---

## 3. How each area is scored

Every area starts at 100. Each finding takes points off by severity:

| Severity | Points | What it means | Examples |
| --- | --- | --- | --- |
| **Blocker** | −15 | Money is being spent on clicks that can't become an application, or results can't be measured at all | A broken form or 404 page with live spend; closed roles still running; no conversion on application submitted |
| **Major** | −8 | A large share of candidates is lost or misled | Apply button below the first phone screen; pay missing or "competitive"; job title differs from the ad; an account wall before the first submit; click ID lost on the way to the ATS |
| **Minor** | −3 | Some candidates lost, or a weaker signal | Vague location; CV required for an hourly role; no offline import of hires; LCP over 2.5 s |
| **Polish** | −1 | A small detail | Inconsistent button labels; UTMs in mixed case |

`ppc-landing-page` and `ppc-tracking` have their own deduction tables; use those points for those two areas. `ppc-reliability` reports waste in pounds: put the pounds in `metrics`, and score each cause by severity here. The floor is 0. When a finding could sit in two areas, put it in the one whose skill fixes it, and count it once.

**Overall** is the weighted average of the areas that apply:

| Area | Weight | Skill |
| --- | --- | --- |
| Tracking | 20 | `ppc-tracking` |
| Landing page | 15 | `ppc-landing-page` |
| Apply flow | 15 | `ppc-apply-flow` |
| Message match | 15 | `ppc-message-match` |
| Reliability | 10 | `ppc-reliability` |
| Job ads | 10 | `ppc-job-ads` |
| Speed | 10 | `ppc-speed` |
| Candidate journey | 5 | `ppc-candidate-journey` |

Weights are relative. An area that couldn't be looked at (no tracking access, no ATS numbers) is `null`, not 100, and the report says why.

## 4. What the overall score means

| Score | Verdict | Meaning |
| --- | --- | --- |
| 90–100 | **Ready for spend** | Clicks can become applications, and you can see which ones did. |
| 75–89 | **Nearly there** | Works, but a share of candidates is being lost or not measured. |
| 60–74 | **Needs work** | Real waste. Fix before raising budgets. |
| Below 60 | **Not ready** | Spend is going on clicks that can't apply, or nobody can tell. |

**Gates:**
- **Any blocker still open makes the verdict Not ready,** whatever the score.
- **Any major still open caps the verdict at Nearly there.**

The report card applies both gates on its own from the `left` list. Then list **the three fixes that would add the most points** (severity points × the area weight ÷ the sum of the weights that apply, rounded up), open blockers first.

## 5. The HTML report card

Copy [`report-template.html`](report-template.html) into the project as `.ppc-review/report.html` (or next to the client's audit files) and replace the JSON in `<script id="report-data">`, keeping the shape the template shows:

- Area keys are `journey`, `landing`, `apply`, `match`, `ads`, `tracking`, `reliability` and `speed`. Use `null` for an area that couldn't be looked at.
- `inputs` lists what the review was given (`"Google Ads ads export, 1 Nov to 30 Nov"`), so the reader knows what it rests on.
- `checks` lists every check that ran, not only the failures, with `result` `pass`, `fixed`, `fail`, `manual` or `na`.
- `left` items carry a `severity`, which drives the gates.
- `metrics` holds the numbers that tell the story: spend wasted a month, apply rate, cost per application, click IDs reaching the ATS.

### Area drill-downs

Clicking an area card opens a plain-English breakdown of that score, built from `details`, one entry per area you scored:

```json
"details": {
  "match": {
    "summary": "One or two plain sentences: what was wrong and what is true now.",
    "looked_at": ["14 Google Ads RSAs and 3 Meta ads pointing at /jobs/warehouse-daventry", "The first phone screen and the apply flow"],
    "deductions": [
      { "severity": "major", "points": 8, "status": "fixed", "text": "The ads said Warehouse Operative; the page said Fulfilment Associate II", "where": "/jobs/warehouse-daventry, hero", "snippet": "- <h1>Fulfilment Associate II</h1>\n+ <h1>Warehouse Operative, nights, £13.20 an hour</h1>" }
    ],
    "screenshot": "shots/match.png",
    "caption": "What the screenshot shows"
  }
}
```

- Write for someone who doesn't run ads. `looked_at` lists what you actually opened, counted or clicked.
- Each finding is one deduction with the points from section 3 and `status` `fixed` or `open`. Open points should add up to 100 minus the after score, and fixed points to the gap from before.
- `snippet` is real copy or code, trimmed, never invented. `screenshot` is optional, a path relative to `report.html`.
- `?public` hides URLs, file paths and the detail of open items. Don't put the client's spend in `summary` if the report might go wider than the client.

## 6. History

Keep `.ppc-review/history.json`: an array of `{ "date", "overall", "scores" }`, newest last, one file per client or campaign. Pass earlier entries in as `history`, so the card shows the trend.

---

## Report format in chat

```
## PPC review: <client>, <campaign or role family> (<date range>)

**54 → 91 · Ready for spend** (48 at the last review on 3 November)
No blockers or major issues open.
Given: Google Ads ads and landing page exports (Nov), GA4 and GTM read access, ATS stage counts (Nov). Not given: Meta tracking access.

| Area | Before | After |
| --- | --- | --- |
| Tracking | 52 | 92 |
| Landing page | 61 | 94 |
| ... | | |

### Money first
- £1,840 last month on 3 closed roles and 1 page returning "no longer available"; paused, monitoring set up

### Fixed
Grouped by skill, one line each with where.

### Needs the client or the ATS
- ...

### Next three fixes
1. +2 · Tracking · Import hires from the ATS against the gclid
2. ...

Report card: .ppc-review/report.html (shareable view: report.html?public)
```
