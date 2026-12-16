---
name: ppc-reliability
description: Find and stop paid recruitment spend that can't produce an application: broken forms, dead job links, 404s, ATS outages, expired or filled roles still running, and conversion tracking that silently stopped. Sets up uptime monitoring, Google Ads link checking, a daily closed-roles check against the ATS or job feed, and alerting. Use when auditing an account for waste, after a site or ATS change, when applications suddenly drop, or when setting up monitoring for a client.
---

# Reliability

The cheapest saving in recruitment PPC is spend on things that can't work: a job that closed on Friday and ran all weekend, a form that broke in a release, an ATS that was down for six hours. The ad platform doesn't flag any of it. You just see clicks and no applications.

## How to use this skill

**What you need first:** every final URL in the account with its spend (the ads or landing pages report), and the list of live roles (the job feed URL or an ATS export). Claude doesn't log into ad accounts by itself, so these come from the person: pasted text, an exported CSV, screenshots, or a connected ad platform if one is set up. If something is missing, ask for it and say where to find it before starting; [`ppc-review`](../ppc-review/SKILL.md) section 1 lists where each export lives.

**Auditing:**
1. Export every final URL in the account (ads, sitelinks, keywords with their own URLs) and the list of live roles from the ATS or job feed.
2. Run the checks in sections 1 to 4. Note every failure with the URL, the campaign and the spend since it broke.
3. Report the cost of what you found, then the monitoring you've set up.

**Setting up:** section 5 is the minimum monitoring for any account with live recruitment spend.

---

## 1. Dead links and broken pages

- [ ] Every final URL returns 200, after redirects, on mobile and desktop.
- [ ] No redirect chains longer than two hops; none that drop the query string (`ppc-tracking`).
- [ ] The page still shows the apply button. A 200 page that says "This job is no longer available" is a dead link that the platform can't see.
- [ ] Google's AdsBot can reach it. Pages that error for AdsBot, or need a login, get disapproved as "Destination not working" ([Google Ads policy](https://support.google.com/adspolicy/answer/16428019)). Test with the AdsBot user agent, not just your browser.
- [ ] Display URL domain and final URL domain match, including after redirects, or the ad is disapproved for destination mismatch ([Google Ads policy](https://support.google.com/adspolicy/answer/6368661)).

Google disapproves broken destinations, but it doesn't catch a page that loads fine and says the job has closed. That's on you.

## 2. Expired and filled roles

- **Compare live ads to live roles every day.** Pull the open roles from the ATS or the XML job feed, match them to ad groups or campaigns (by job ID in a label or URL parameter), and pause anything whose role has closed.
- **Use the job ID, not the title.** Titles repeat across sites and dates.
- **Watch "evergreen" roles.** If the client hires continuously, confirm it monthly; "evergreen" often means "nobody told us it closed".
- **Google for Jobs:** set `validThrough` on `JobPosting` markup when the role has a closing date, and remove the markup or return 404/410 when it fills ([Google Search Central](https://developers.google.com/search/docs/appearance/structured-data/job-posting)).
- **Report the waste in money**: spend on closed roles since they closed. It's the number that gets the client to fix the feed.

## 3. Broken forms and the ATS

- **Submit a test application daily**, end to end, into the ATS (flag it as a test so recruiters ignore it, or use a test requisition). A form can load, look fine and fail on submit.
- **Check the ATS status page** and subscribe to it. Most enterprise ATSs publish one.
- **Check file upload separately.** It's the step that breaks most often after a change.
- **After every site release**, run the test application before you go home.

## 4. Tracking that silently stopped

- **Alert if a primary conversion records zero in 24 hours** on an account that normally gets some. Google Ads doesn't warn you quickly.
- **Alert on a sharp drop**: conversions down more than half against the same day last week, with clicks flat.
- A tracking failure looks exactly like a landing page failure in the numbers. Check both before changing bids.

## 5. Minimum monitoring

| Check | Tool | How often | If it fails |
| --- | --- | --- | --- |
| Top landing pages return 200 and contain the apply button text | Uptime monitor with a keyword check (UptimeRobot free plan checks 50 monitors every 5 minutes, [UptimeRobot](https://uptimerobot.com/pricing/)) | 5 min | Alert the account owner; pause the ad group if down 30+ min |
| Every final URL in the account | Google Ads Scripts Link Checker, which checks ads, keywords and sitelinks, emails alerts and can look for failure text on the page ([Google Ads Scripts](https://developers.google.com/google-ads/scripts/docs/solutions/link-checker)) | Hourly | Email list; script pauses the ad |
| Closed roles still spending | Script or sheet comparing ATS feed to ad labels | Daily | Pause; log cost wasted |
| Test application reaches the ATS | Scheduled browser test or a person with a checklist | Daily | Alert owner and client |
| Conversions in last 24h > 0 | Google Ads automated rule or script | Daily | Alert; check tags |

Free tiers have commercial-use limits. Check the terms before using one for a client.

- **Alerts go to a channel people read** (team chat, not a shared inbox), with the campaign name and a link in the message.
- **Someone owns each alert.** Write down who, and who covers weekends. A role closing on Friday afternoon is the common case.

---

## Review output format

```
## Reliability audit: <client> (<date range>)

Spend that couldn't convert: £2,340 (11% of spend)
- £1,610 on 14 closed roles (closed 3 to 19 days before the ads stopped)
- £480 on /jobs/forklift-driver-corby returning "no longer available" (200)
- £250 during ATS outage, 2 Dec 09:10 to 15:40

### Fixed
- Paused 14 ad groups for closed roles
- Link Checker script installed, hourly, alerts to #ppc-alerts

### Set up
- UptimeRobot keyword monitors on top 20 landing pages ("Apply")
- Daily closed-role check against the XML feed (job_id in ad group label)

### Needs the client
- Feed doesn't remove filled roles for up to a week; ask the ATS admin to fix.
```
