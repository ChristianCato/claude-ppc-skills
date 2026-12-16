<img src="assets/banner.svg" alt="Claude PPC skills: stop paying for clicks that can't apply" width="100%">

<img src="assets/mascot.svg" alt="The PPC cursor: an arrow pointer in a headset with a lanyard badge" width="150" align="right">

# <img src="assets/logo.svg" alt="" width="40" align="top"> Claude PPC skills

I run PPC at a recruitment marketing agency. Most of the wasted spend I find in audits happens after the click: a landing page that says "Fulfilment Associate II" when the ad said "Warehouse Operative", an apply button below the fold, a Workday redirect that throws away the gclid, a role that closed on Friday and spent all weekend.

I'd been checking the same things by hand on every audit, so I wrote them down as Claude Code skills. Give Claude a landing page, an ad account export or a GTM container and it works through the list, fixes what it can and tells you what's left. The rules lean on Google, Meta and LinkedIn's own documentation, and each skill links to the source wherever a rule depends on one. I checked the facts in December 2026; platforms change, so follow the link before you build on a detail.

This is for our team first. Visual design and UI copy live in my other repo, [claude-ui-skills](https://github.com/ChristianCato/claude-ui-skills).

| Skill | Looks at | Scored |
| --- | --- | --- |
| [`ppc-landing-page`](skills/ppc-landing-page/SKILL.md) | One goal, the first phone screen, pay and job facts, trust, form length, what to A/B test first | out of 100 |
| [`ppc-apply-flow`](skills/ppc-apply-flow/SKILL.md) | Steps, fields, account walls, CV upload on a phone, hand-off to the ATS, where people drop out | |
| [`ppc-message-match`](skills/ppc-message-match/SKILL.md) | Ad vs page: job title, pay, location, hours and every promise in the ad | |
| [`ppc-job-ads`](skills/ppc-job-ads/SKILL.md) | Searchable titles vs internal titles, pay in the ad, platform character limits, employment ad rules | |
| [`ppc-tracking`](skills/ppc-tracking/SKILL.md) | Consent mode v2, GA4 events, Google Ads conversions, cross-domain to the ATS, offline import of hires, UTMs | out of 100 |
| [`ppc-reliability`](skills/ppc-reliability/SKILL.md) | Dead links, broken forms, closed roles still spending, tracking that stopped, alerting | in £ wasted |
| [`ppc-speed`](skills/ppc-speed/SKILL.md) | Core Web Vitals on real mobile data and what landing page experience does to Quality Score | |
| [`ppc-candidate-journey`](skills/ppc-candidate-journey/SKILL.md) | Ad to page to apply to ATS to follow-up, remarketing, cost per interview | |

The scores are there to rank fixes and show progress between audits. Each one lists every deduction, so you can argue with it.

## ppc-landing-page

<img src="assets/landing-page-audit.svg" alt="An example landing page audit scored 61 out of 100, with five deductions listed next to a phone wireframe" width="100%">

It reviews the page on a 390px phone screen first, because that's where most applies come from (71% in Appcast's 2025 data). Before anything else it checks that five things are visible without scrolling: the job title from the ad, pay with a unit, a real location, contract and hours, and the apply button.

- One action per page; navigation, "other jobs" and newsletter sign-ups are exits
- Pay as a number. "Competitive" costs 10 points
- No account creation before the first submit
- CV optional for hourly and shift roles
- Trust from real things: employer name, site photos, reviews with a source, a named recruiter
- A/B tests in a set order, starting with pay above the fold, never button colour

## ppc-apply-flow

<img src="assets/apply-flow-funnel.svg" alt="An example apply funnel: 1,000 visits fall to 31 applications, with two thirds lost at the create-an-account step" width="100%">

It walks the flow on a phone and writes every screen down before judging it, then finds the biggest relative drop. Usually that's the account wall or the CV upload. It also checks the hand-off: whether the gclid and source survive the redirect into Greenhouse (`gh_src`), iCIMS (`iis`/`iisn`), Workday or whatever ATS the client uses.

## ppc-message-match

<img src="assets/message-match-before-after.svg" alt="Four rows comparing what an ad said, what the landing page said and what it says now: job title, pay, location and the apply promise" width="100%">

It fills in a match table for every ad pointing at a page. The title and pay should match word for word, and the location has to be at least as specific as the ad's. Any promise in the ad, like "Apply in 2 minutes" or "No CV needed", has to survive the apply flow. When the page is vaguer than the ad, it fixes the page. When the ad promises something the job doesn't offer, it fixes the ad.

## ppc-job-ads

<img src="assets/job-ads-titles.svg" alt="Internal job titles rewritten as the titles candidates search for, with character counts under the 30-character headline limit" width="100%">

Candidates search for "Class 1 HGV Driver", not "Logistics Operative Level 2 (C+E)". This skill picks the searched title, keeps the internal one for the description, and writes to each platform's limits: 30 and 90 characters for search ads, 27 for a Meta headline and about 150 for LinkedIn intro text. It also covers the employment rules on Meta and Google, and where UK pay transparency law stands (the government said in November 2026 it will legislate).

## ppc-tracking

<img src="assets/tracking-chain.svg" alt="Tracking chain from ad click to landing page, apply start, ATS submit and hire, with the hire imported back to Google Ads, all behind consent mode v2" width="100%">

It runs a test click with `?gclid=TEST123` through a full application and watches what fires, under which consent state and on which domain. Then it scores the setup out of 100. The big deductions are missing consent mode (−20), no conversion on a submitted application (−20) and a click ID lost on the way to the ATS (−12). It covers the 2026 changes as well: enhanced conversions for leads through Data Manager, the Data Manager API for new integrations, and the 63-day window for leads uploads.

## ppc-reliability

<img src="assets/reliability-checks.svg" alt="A table of reliability checks: landing pages up, test application reaches the ATS, final URLs resolve, closed roles still spending, conversions in the last 24 hours" width="100%">

It reports the money first: spend on closed roles since they closed, on pages that say "no longer available" with a 200 status, and during ATS outages. Then it sets up the minimum monitoring, which is a keyword uptime check on the top landing pages, Google's Link Checker script and a daily check of live ads against the job feed by job ID.

## ppc-speed

<img src="assets/speed-thresholds.svg" alt="Core Web Vitals thresholds for LCP, INP and CLS, with an example page marked poor on LCP and needs work on INP" width="100%">

It measures field data at the 75th percentile on mobile, starting with the pages that get the most spend. On a job page the cause is usually a 2 MB hero photo, a chat widget, five pixels loading at once or an ATS iframe. It won't speed a page up by removing the consent banner or the Google tag.

## ppc-candidate-journey

<img src="assets/candidate-journey.svg" alt="Candidate journey from ad to landing page, apply, ATS and follow-up, with the reason candidates drop out at each step" width="100%">

PPC reporting tends to stop at "application submitted", but the client is paying for hires. This one maps cost per stage through to interview, and it nearly always finds the biggest loss after the form. Applications sit for days before anyone calls. It then plans remarketing to people who started an application and didn't finish, inside Meta's Employment category rules and with short windows.

## Install

**As a plugin.** The repo is private, so you'll need access to it and a GitHub login in your terminal (`gh auth login`). Then, inside Claude Code:

```
/plugin marketplace add ChristianCato/claude-ppc-skills
/plugin install ppc-skills@claude-ppc-skills
```

**By hand.** Copy the folders into your personal skills folder so they work in every project:

```bash
git clone https://github.com/ChristianCato/claude-ppc-skills
cp -r claude-ppc-skills/skills/* ~/.claude/skills/
```

On Windows (PowerShell):

```powershell
git clone https://github.com/ChristianCato/claude-ppc-skills
Copy-Item -Recurse claude-ppc-skills\skills\* $env:USERPROFILE\.claude\skills\
```

Restart Claude Code afterwards so it picks them up.

## Use

You don't have to name the skills. Claude loads them when a request fits:

> Audit the landing page for the Leeds HGV campaign: https://careers.example.co.uk/jobs/hgv-leeds

> Why are we getting clicks but no applications on the care roles?

> Write RSA headlines for a night-shift Warehouse Operative in Daventry, £13.20 an hour

> Check our GTM container and tell me if apply submits are tracked properly

Or call them directly, for example `/ppc-tracking` or `/ppc-message-match`. For a full audit, ask for the journey first and let it point you at the others.

A review comes back in this shape, so you can check every change:

```
## Landing page review: Care Assistant, Bristol (/jobs/care-assistant-bristol)

Score: 61/100 (mobile)
- −12 Apply button below the fold at 390px (hero image 520px tall)
- −10 Pay missing above the fold; ad says £12.60 an hour
- −8  Three exits: nav, "other jobs", newsletter
- −6  LCP 4.1s, hero image 2.1 MB
- −3  No shift pattern or start date

### Fixed
- [Above the fold] Hero image cut to 180px, button now at 610px (Hero.tsx:14)
- [Exits] Removed nav and newsletter on this page (Layout.tsx:8)

### Needs the client or the ATS
- Confirm the night-shift rate so it can go on the page.

### Test first
- Pay above the fold vs below: currently hidden, client undecided.
```

## Make them yours

Each skill is one Markdown file, and every rule in it is a default. If a client has its own UTM convention, ATS or banned words, edit the matching `SKILL.md` in `skills/` and the next review follows it.

```
claude-ppc-skills/
├── .claude-plugin/
│   ├── plugin.json
│   └── marketplace.json
├── skills/
│   ├── ppc-landing-page/SKILL.md
│   ├── ppc-apply-flow/SKILL.md
│   ├── ppc-message-match/SKILL.md
│   ├── ppc-job-ads/SKILL.md
│   ├── ppc-tracking/SKILL.md
│   ├── ppc-reliability/SKILL.md
│   ├── ppc-speed/SKILL.md
│   └── ppc-candidate-journey/SKILL.md
└── assets/            images for this page
```

---

If a rule's out of date or made something worse, tell me or open an issue. Platform documentation moves faster than I can re-check it.

[Christian Cato](https://github.com/ChristianCato). MIT licence.
