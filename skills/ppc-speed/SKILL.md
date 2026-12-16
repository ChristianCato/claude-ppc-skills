---
name: ppc-speed
description: Check and improve the speed of landing pages that receive paid recruitment traffic, and explain what it costs. Covers Core Web Vitals (LCP, INP, CLS) on real mobile data, how landing page experience feeds Google Ads Quality Score and cost per click, the Google Ads landing pages report, and the usual fixes for job and careers pages (hero images, chat widgets, tag bloat, ATS iframes). Use when a landing page is slow, when Quality Score shows "below average" landing page experience, or before launching a new careers site or landing page template.
---

# Speed for paid traffic

You pay for the click whether the page loads or not. A slow page loses some of those people before they see the job, and Google counts the experience against you in the auction.

## Why it costs money

- **Quality Score** has three parts: expected click-through rate, ad relevance and landing page experience ([Google Ads Help](https://support.google.com/google-ads/answer/6167118)). Google calls it a diagnostic, not an auction input; the auction uses ad quality signals that it reflects.
- **Ad quality feeds Ad Rank**, and Google says higher-quality ads can often lead to lower CPCs ([Google Ads Help](https://support.google.com/google-ads/answer/1722122)).
- **Landing page experience** is how relevant and useful the page is to people who click ([Google Ads Help](https://support.google.com/google-ads/answer/2404197)). Google's own advice for improving it includes making the page fast and easy on mobile ([Google Ads Help](https://support.google.com/google-ads/answer/6238826)).
- You'll see the widely quoted "53% of mobile visits are abandoned after 3 seconds". It's Google data from 2015 to 2016 ([Google blog, 2016](https://blog.google/products/admanager/the-need-for-mobile-speed/)). Use it as direction, not as a current number, and say how old it is if you quote it.

## How to use this skill

**What you need first:** the landing page URLs with the most spend (Google Ads › Landing pages report); the skill measures the rest itself. Claude doesn't log into ad accounts by itself, so these come from the person: pasted text, an exported CSV, screenshots, or a connected ad platform if one is set up. If something is missing, ask for it and say where to find it before starting; [`ppc-review`](../ppc-review/SKILL.md) section 1 lists where each export lives.

1. Measure field data first: PageSpeed Insights for each top landing page URL (by spend), mobile tab. Field data is real Chrome users over the last 28 days at the 75th percentile ([PageSpeed Insights docs](https://developers.google.com/speed/docs/insights/v5/about)). If there isn't enough traffic for field data, use the origin's data and lab results, and say so.
2. Check Google Ads › Landing pages for mobile speed score and mobile-friendly click rate ([Google Ads Help](https://support.google.com/google-ads/answer/7450207)), and Quality Score columns by keyword.
3. Find the cause with the lab report (PageSpeed Insights diagnostics, or Chrome DevTools Performance on a throttled phone profile).
4. Fix, then re-measure in the lab straight away and in field data after 28 days.

---

## Thresholds

"Good" at the 75th percentile of real mobile visits ([web.dev](https://web.dev/articles/vitals)):

| Metric | What it means | Good | Poor |
| --- | --- | --- | --- |
| LCP, Largest Contentful Paint | the main content has appeared | ≤ 2.5 s | > 4 s |
| INP, Interaction to Next Paint | the page reacts when tapped | ≤ 200 ms | > 500 ms |
| CLS, Cumulative Layout Shift | things don't jump around | ≤ 0.1 | > 0.25 |

INP replaced FID in March 2024 ([web.dev](https://web.dev/blog/inp-cwv-march-12)); ignore any report still quoting FID.

## Usual causes on job pages, and the fix

**Slow LCP**
- Huge hero photo. Serve it at the size it displays (around 800px wide for phones), as AVIF or WebP, with `fetchpriority="high"` and no lazy-loading on that one image. Or drop the photo and let the job title be the largest element.
- Hero text in a web font that loads late. Use `font-display: swap` and preload the one font file the H1 needs, or use a system font for the H1.
- Server slow to respond. Cache the job page HTML; most job pages change once a day at most.

**Poor INP**
- Chat widgets, cookie banners, heatmaps and five ad pixels all loading at once. Load chat on interaction or after a delay; move pixels into GTM with sensible triggers; remove tags nobody uses.
- Heavy client-side frameworks rendering a page that's mostly text. Server-render the job content.

**High CLS**
- Cookie banner pushing content down. Overlay it instead.
- Images and embeds without `width` and `height`.
- The apply button moving when a late element loads above it. That's the worst case, because people tap the wrong thing.

**ATS iframes**
- An embedded ATS form is often the slowest thing on the page and you can't optimise it. Put the short form on your own page and hand over to the ATS after the first submit (`ppc-apply-flow`).

## Rules

- **Measure on mobile.** Most paid recruitment traffic is on phones.
- **Measure the URL the ad uses**, with its parameters, not just the clean URL. Some redirect or consent setups only trigger with `gclid` present.
- **Fix the page with the most spend first**, not the slowest page.
- **Don't trade tracking for speed.** Removing the consent banner or the Google tag makes the page faster and the account blind. Load them well instead.

---

## Review output format

```
## Speed review: <client>, top 5 landing pages by spend (mobile, field data)

| URL | Spend 30d | LCP | INP | CLS | QS LPE |
| --- | --- | --- | --- | --- | --- |
| /jobs/care-assistant-bristol | £3,200 | 4.1 s | 240 ms | 0.04 | Below avg |

### Fixed
- Hero image 2.1 MB JPEG → 84 KB AVIF at 800w, fetchpriority high (Hero.tsx:14). Lab LCP 4.3 s → 1.9 s
- Chat widget now loads on first tap (layout.tsx:31)

### Re-check
- Field data on 12 January (28-day window)

### Needs the client
- ATS iframe adds 1.6 s; consider short form on page.
```
