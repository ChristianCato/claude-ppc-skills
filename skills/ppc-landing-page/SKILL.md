---
name: ppc-landing-page
description: Audit and improve a recruitment landing page that receives paid traffic, from a conversion point of view. Covers one goal per page, what has to sit above the fold, pay and job facts, trust signals, form length, exits, mobile layout and what to A/B test first, with a score out of 100. Use when asked to review, build, fix or score a job, careers or campaign landing page for Google Ads, Meta, LinkedIn or job board traffic, or when cost per application is high and nobody knows why.
---

# Landing pages for paid recruitment traffic

Someone clicked an ad for a job. The page has one job: get them to start an application. Everything on it either helps that or gets in the way. Every rule below is a default; break one only with a clear reason and say what it is.

Visual design, colour and type belong to the UI skills (`ui-polish`, `web-design`). This skill looks at the page as a conversion step.

## How to use this skill

**What you need first:** the page URL (or its code), the ads that send traffic to it, and the role it's for. Claude doesn't log into ad accounts by itself, so these come from the person: pasted text, an exported CSV, screenshots, or a connected ad platform if one is set up. If something is missing, ask for it and say where to find it before starting; [`ppc-review`](../ppc-review/SKILL.md) section 1 lists where each export lives.

**Reviewing a page:**
1. Get the URL or the code, the ad(s) sending traffic to it, and the target role. If you can, load it at 390px wide (a common phone width) as well as desktop.
2. Go through the sections below in order. Note each problem with where it is (file and line, or a description of the element).
3. Score it with the table at the bottom. List every deduction.
4. Apply the fixes you can make in code. List the ones that need the client or the ATS.
5. Report in the output format at the end.

**Building a page:** treat sections 1 to 6 as the spec.

---

## 1. One goal

- **One primary action: start the application.** Not "register interest", "join our talent community" and "apply" all at once.
- **Count the exits.** Main navigation, "other jobs", newsletter sign-up, social links, footer link farms. Each one is a way to leave. On a paid page keep the logo (not linked, or linked to the careers home at most), the apply button, and legal links in the footer.
- **One role, or one tightly related group, per page.** A page for "Care Assistant, Bristol" converts better from a "care assistant Bristol" ad than a generic "Careers at Acme" page. If you need many roles, use a filtered job list where every result is the same kind of job in the same place.
- **The apply button repeats** after each major section on long pages, and the label is the same every time.

## 2. Above the fold (first screen on a phone)

On a 390 × 844 viewport, without scrolling, the candidate should see:

- [ ] **The job title** they searched for, matching the ad (see `ppc-message-match`).
- [ ] **Pay**, as a number or range, with the unit ("£12.60 an hour", "£38,000 to £42,000"). "Competitive" is not pay.
- [ ] **Location**, specific enough to judge the commute (town and postcode area, or "remote, UK").
- [ ] **Contract and hours**: permanent or temporary, full or part time, shift pattern if it's shift work.
- [ ] **The apply button**, full width, at least 44px tall, saying what happens ("Apply in 2 minutes", "Start application").

If any of those five is missing, it's the first fix. A hero photo that pushes them below the fold is the usual cause.

## 3. The facts candidates decide on

Below the fold, in this rough order, as short scannable blocks (not a pasted job description):

- What the job is, day to day, in three to six bullets.
- Shifts, start date, overtime, travel.
- Pay detail: overtime rates, bonus, when you get paid, weekly or monthly.
- Requirements, split into must-have and nice-to-have. Licences, certificates and right-to-work go here, stated plainly.
- Benefits that are specific ("28 days holiday plus bank holidays", "free parking on site"). Cut generic ones ("great culture", "fast-paced environment").
- What happens after they apply, and how fast ("We'll call you within two working days").

## 4. Trust signals

Paid visitors don't know the employer yet. Show them it's real:

- **Employer name and logo** clearly. If it's an agency page, say who the client is when you're allowed to, or describe them precisely ("a family-run haulier with 140 trucks").
- **Real photos of the site or team**, not stock. A stock handshake is worse than no photo.
- **Reviews with a source**: Glassdoor or Indeed rating with the number of reviews, linked or attributed.
- **Named people**: who they'd report to, or a recruiter with a phone number.
- **Recognised accreditations** that matter in the sector (CQC rating for care, Disability Confident, Living Wage employer). Only if they're true and current.
- **No fake urgency.** "Only 2 places left!" on an evergreen role trains people to distrust the page.

## 5. The form on the page

If the application starts on the landing page:

- **Ask for the least you need to make contact.** Name, phone or email, and one or two knock-out questions (right to work, licence held). Everything else can come later. Google's own form guidance says to ask for as little data as possible ([web.dev](https://web.dev/articles/payment-and-address-form-best-practices)).
- **No account creation before the first submit.**
- **CV optional at this stage** for frontline, hourly and shift roles. Many candidates apply on a phone that doesn't have their CV on it (Appcast advises against requiring one for that reason, [2026 benchmark report](https://info.appcast.io/hubfs/Whitepaper/Final%20Content%20PDFs/Whitepapers/%5BWhitepaper%5D%202026%20Recruitment%20Marketing%20Benchmark%20Report.pdf)).
- Full detail on fields and steps is in `ppc-apply-flow`.

## 6. Mobile and speed

- Most applies come from phones: 71% of 27.4M applies in Appcast's 2025 data (same report). Review on a phone first.
- **Tap targets** at least 44px, no hover-only content, sticky apply button allowed if it doesn't cover content.
- **Speed** matters for paid traffic because Google's landing page experience feeds Quality Score. See `ppc-speed` for thresholds.

## 7. What to A/B test first

Test the things that change whether someone applies, in this order. Change one thing per test and run it until each variant has enough applications to tell them apart (as a rough floor, 100 apply starts per variant; more if the difference is small).

1. **Pay visible above the fold vs not** (if the client is unsure about showing it).
2. **Short form on the page vs redirect straight to the ATS.**
3. **Apply button label** ("Apply in 2 minutes" vs "Apply now"), only once 1 and 2 are settled.
4. **Headline: job title first vs benefit first** ("Class 1 HGV Driver, Leeds" vs "Home every night: Class 1 HGV Driver").
5. **Hero: real site photo vs no photo** (often the no-photo version wins on mobile because the button moves up).

Don't start with button colour. Don't test on a page with broken tracking (`ppc-tracking`); you'll be comparing noise.

---

## Score out of 100

Start at 100 and deduct. The score is there to rank fixes and to show progress between audits, not as a grade.

| Problem | Deduct |
| --- | --- |
| Apply button not visible on first phone screen | 12 |
| Pay missing or "competitive" | 10 |
| Job title differs from the ad | 10 |
| Location vague ("various", "nationwide") for a site-based role | 6 |
| Two or more competing exits (nav, other jobs, newsletter, socials) | 8 |
| Account creation before first submit | 10 |
| CV required up front for an hourly or shift role | 6 |
| Mobile LCP over 2.5s at p75 (over 4s: deduct 10) | 6 |
| No contract type, hours or shift pattern | 3 |
| No trust signals (employer name, real photo, reviews, named contact) | 6 |
| Stock photography in the hero | 3 |
| No "what happens next" | 3 |
| Fake urgency or fake social proof | 4 |
| Apply button label changes between instances | 2 |
| Tracking for apply start or submit not firing (from `ppc-tracking`) | 10 |

Cap the total deduction for one cause: a slow hero image is a speed problem and a fold problem, so count it once where it does most damage and note the other.

---

## Review output format

```
## Landing page review: <role>, <location> (<url>)

Score: 61/100 (mobile)
- −12 Apply button below the fold at 390px (hero image 520px tall)
- −10 Pay missing above the fold; ad says £12.60 an hour
- −8  Three exits: nav, "other jobs", newsletter
- −6  LCP 4.1s, hero image 2.1 MB
- −3  No shift pattern or start date

### Fixed
- [Above the fold] Hero image cut to 180px, button now at 610px (Hero.tsx:14)
- [Exits] Removed nav and newsletter on /jobs/care-assistant-bristol (Layout.tsx:8)

### Needs the client or the ATS
- Confirm the night-shift rate so it can go on the page.

### Test first
- Pay above the fold vs below: currently hidden, client undecided.
```
