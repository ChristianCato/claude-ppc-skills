---
name: ppc-tracking
description: Audit and set up conversion tracking for recruitment PPC: GA4 events and key events, Google Tag Manager, Google Ads conversion actions for apply starts and completes, consent mode v2, cross-domain tracking to the ATS, offline conversion import of interviews and hires (Data Manager, enhanced conversions for leads, gclid import), Meta and LinkedIn Conversions API, and UTM conventions. Scores the setup out of 100. Use when setting up or checking tracking, when conversions look wrong or have dropped, when moving to a new ATS, or before changing bid strategy.
---

# Tracking for recruitment PPC

If the tracking is wrong, every other decision is wrong with it: bids, budgets, which ads to keep, whether the landing page test won. Check tracking before you trust any number.

Facts below were checked against Google, Meta and LinkedIn documentation in December 2026. Platforms change; follow the source link before you build on a detail.

## How to use this skill

**What you need first:** read access to GTM, GA4 and Google Ads conversions, or screenshots of the tags, triggers and conversion actions, plus the name of the ATS. Claude doesn't log into ad accounts by itself, so these come from the person: pasted text, an exported CSV, screenshots, or a connected ad platform if one is set up. If something is missing, ask for it and say where to find it before starting; [`ppc-review`](../ppc-review/SKILL.md) section 1 lists where each export lives.

**Auditing:**
1. Get access (or screenshots) to GTM, GA4 admin, Google Ads conversions, the consent banner and the ATS. Open the site with Tag Assistant or the browser's network panel.
2. Click a test ad URL (add `?gclid=TEST123` to a landing page URL) and go through a full application. Watch what fires, with which consent state, on which domain.
3. Go through the sections below, then score it with the table at the bottom.
4. Fix what's in your control. List the rest with owners.

**Setting up:** sections 1 to 6 are the build order.

---

## 1. Consent mode v2 (first, because everything depends on it)

- **Four consent types** must be set: `ad_storage`, `analytics_storage`, `ad_user_data`, `ad_personalization` ([Google tag docs](https://developers.google.com/tag-platform/security/concepts/consent-mode)).
- **Defaults are set before any Google tag fires**, denied for UK and EEA visitors, then updated when the visitor chooses.
- **Basic vs advanced.** Basic blocks Google tags until the visitor consents, so Google gets nothing from people who decline. Advanced loads tags with consent denied and sends cookieless pings, which lets Google model conversions more accurately ([Google Ads Help](https://support.google.com/google-ads/answer/10000067)). Pick with the client's legal or privacy owner; don't decide it for them.
- **`ad_user_data` is required for UK, EEA and Swiss traffic** for measurement such as enhanced conversions ([Google Ads Help](https://support.google.com/google-ads/answer/13802165)). Without it, Google Ads conversions from those visitors stop counting properly.
- **Use a consent banner (CMP) with a Google consent mode integration.** Google requires a certified CMP for publishers serving ads in the UK and EEA ([AdSense Help](https://support.google.com/adsense/answer/13554116)); for advertisers, a certified CMP is the easiest way to get the signals right.
- **Check it works:** decline on the banner, then confirm in Tag Assistant that the consent state shows denied and that no `_ga` or `_gcl` cookies are set.
- GA4 only models users who declined once a property has enough traffic: at least 1,000 events a day with analytics consent denied for 7 days, and 1,000 daily users who granted it on at least 7 of the last 28 days ([GA4 Help](https://support.google.com/analytics/answer/11161109)). Smaller sites will see gaps. Say so in reporting.

## 2. GA4 events

Track each step of the apply flow as an event, so drop-off is visible (`ppc-apply-flow`).

| Step | Event | Notes |
| --- | --- | --- |
| Lands on job page | `page_view` | automatic; add `job_id`, `job_title` as parameters if you can |
| Clicks apply | `apply_click` (custom) | button click; useful when the form is on another domain |
| Starts the form | `form_start` | enhanced measurement, fires on first interaction ([GA4 Help](https://support.google.com/analytics/answer/9216061)) |
| Submits the application | `generate_lead` | Google's recommended lead event; add `lead_source`, `job_id` ([GA4 events reference](https://developers.google.com/analytics/devguides/collection/ga4/reference/events)) |
| Interview, offer, hire (from ATS) | `qualify_lead`, `close_convert_lead` or offline import | see section 5 |

- **Mark `generate_lead` as a key event** (GA4's name for what used to be conversions). Key events can then be imported into Google Ads ([GA4 Help](https://support.google.com/analytics/answer/13965727)).
- **Enhanced measurement's `form_submit` is unreliable** for multi-step and iframe forms. Fire `generate_lead` from the real success state (thank-you page or success callback), not the button click.
- **Limits:** event and parameter names 40 characters, parameter values 100 characters, 25 parameters per event ([GA4 Help](https://support.google.com/analytics/answer/9267744)). Use snake_case, lower case, and never put personal data in parameters.
- **Data retention** is 2 or 14 months on standard properties and only affects explorations ([GA4 Help](https://support.google.com/analytics/answer/7667196)). Set it to 14.

## 3. Google Ads conversion actions

- **Primary conversion = the step you bid on.** For most recruitment accounts that's application submitted. Set apply starts and clicks as secondary (observed, not bid on).
- **Move the primary closer to the hire when there's volume.** If the ATS can send back "interviewed" or "hired" and there are enough of them (as a rough guide, 30+ a month per campaign), bid on that instead, or give it a value.
- **One count per application** ("One" counting), so a candidate who submits twice isn't double-counted.
- **Values:** if some roles are worth more (a hard-to-fill nurse vs a seasonal picker), give conversions a value per role or role family, and let value-based bidding use it.
- **Native Google Ads tag or GA4 import, not both** as primary for the same action. Pick one source of truth.
- **The Google tag or Conversion Linker on every page**, so the click ID is stored in first-party cookies ([GTM Help](https://support.google.com/tagmanager/answer/7549390)).
- **Enhanced conversions** on the apply submit, sending hashed email and phone (with `ad_user_data` consent). In April 2026 Google merged the web and leads settings into one ([Google Ads Help](https://support.google.com/google-ads/answer/2998031)).

## 4. Cross-domain and the ATS

- If the application finishes on the ATS's domain, either:
  - add the same GA4 tag to the ATS and list both domains under Admin › Data streams › Configure tag settings › Configure your domains, so GA4 passes `_gl` between them ([GA4 Help](https://support.google.com/analytics/answer/10071811)); or
  - if the ATS won't take your tag, pass `gclid` and UTMs into the ATS (hidden fields or URL parameters) and send conversions back offline (section 5).
- **Redirects must keep the query string.** Test with a `?gclid=TEST123` click and check it reaches the final page ([Google Ads Help](https://support.google.com/google-ads/answer/15629968)).
- Add the ATS domain to GA4's unwanted referrals if the candidate comes back to your site, so it doesn't start a new "referral" session.

## 5. Offline conversions: interviews and hires

This is what lets the platforms find people who get hired, not just people who apply.

- **Store the click IDs** (`gclid`, `gbraid`, `wbraid`) and the candidate's email against the ATS record at apply.
- **Google Ads:** Google recommends enhanced conversions for leads, set up through Data Manager; gclid import still works and you should keep sending gclids ([Google Ads Help](https://support.google.com/google-ads/answer/2998031)). From 15 June 2026 new API integrations must use the Data Manager API ([Google Ads API docs](https://developers.google.com/google-ads/api/docs/conversions/upload-offline)).
- **Timing:** conversions more than 90 days after the click aren't imported, or 63 days for enhanced conversions for leads ([Google Ads Help](https://support.google.com/google-ads/answer/15081888)). Hiring can take longer, so import "interviewed" (fast) as well as "hired" (slow). Wait 4 to 6 hours after creating a conversion action before the first upload ([Google Ads Help](https://support.google.com/google-ads/answer/7012522)).
- **Send the consent state** with each upload.
- **Meta Conversions API:** send apply and hire events server-side; to deduplicate against the pixel, `event_id` and `event_name` must match within 48 hours ([Meta docs](https://developers.facebook.com/documentation/ads-commerce/conversions-api/deduplicate-pixel-and-server-events)).
- **LinkedIn Conversions API:** create a conversion rule with method `CONVERSIONS_API` and send events with at least one identifier, such as a hashed email ([Microsoft Learn](https://learn.microsoft.com/en-us/linkedin/marketing/integrations/ads-reporting/conversions-api)).
- Automate it. A weekly CSV upload that depends on one person stops the week they're on holiday.

## 6. UTM conventions

- **Google Ads: leave auto-tagging on.** In GA4, auto-tagging always overrides manual UTMs ([Google Ads Help](https://support.google.com/google-ads/answer/3095550)). Add UTMs anyway if the ATS needs them for source reporting, because the ATS can't read a gclid.
- **Lower case, always.** GA4 UTM values are case-sensitive ([GA4 Help](https://support.google.com/analytics/answer/10917952)); `Facebook` and `facebook` become two sources.
- **Mediums that GA4 recognises as paid**: anything matching `^(.*cp.*|ppc|retargeting|paid.*)$` goes to Paid Search or Paid Social depending on the source ([GA4 Help](https://support.google.com/analytics/answer/9756891)). Use `cpc` for search and `paid_social` for social.
- A house convention that works:

```
utm_source    google | meta | linkedin | indeed | tiktok
utm_medium    cpc | paid_social | job_board | email
utm_campaign  <client>_<role-family>_<location>_<yyyymm>   e.g. acme_hgv_leeds_202612
utm_content   <ad or creative id>
utm_term      <keyword>  (search only)
utm_id        <platform campaign id>
```

- Write the convention down in a shared sheet with a builder, and reject links that don't follow it.

---

## Score out of 100

Start at 100 and deduct. List every deduction with evidence (a screenshot, a Tag Assistant result, a network request).

| Problem | Deduct |
| --- | --- |
| Consent mode missing, or tags firing before consent defaults | 20 |
| `ad_user_data` / `ad_personalization` not set (v1 only) | 10 |
| No conversion on application submitted (only clicks or page views) | 20 |
| Primary conversion is a click or apply start, not a submit or later | 10 |
| Click ID lost on the way to the ATS | 12 |
| No offline import of interview or hire | 8 |
| Conversions double-counted (two primaries for one action, "Every" counting) | 8 |
| No enhanced conversions | 5 |
| GA4 retention left at 2 months | 2 |
| UTMs inconsistent (mixed case, free-text mediums) | 5 |
| No per-step events in the apply flow | 5 |
| Meta or LinkedIn running with browser pixel only, no Conversions API | 5 |

---

## Review output format

```
## Tracking audit: <client> (<date>)

Score: 58/100
- −12 gclid dropped at redirect to Workday (302 strips query string)
- −10 Primary conversion is "Apply click" (button), not submit
- −8  No offline import; ATS stores source as free text
- −5  No enhanced conversions
- −5  utm_medium values: "CPC", "cpc", "paid", "Paid-Social"
- −2  GA4 retention 2 months

### Fixed
- [GTM] generate_lead now fires on ATS success callback (GTM: "GA4 - generate_lead", v42)
- [GA4] Retention set to 14 months

### Needs the client or ATS
- Workday redirect to keep query string (ATS admin)
- Custom field for gclid on candidate record

### Before changing bids
- Wait for 30 days of clean submit data; current numbers count button clicks.
```
