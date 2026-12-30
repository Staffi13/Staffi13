# How I Achieved 100/100 Lighthouse Scores
## Six measurements, three pages and one reason to check the HTML first

*By Staffi Aleria · Written with AI assistance based on saved Lighthouse reports for the Norsia portfolio.*

One of the easiest ways to get a reassuring performance score is to measure yesterday’s build.

While rolling out the English version of [my portfolio](https://norsia.pages.dev/en/), an early sitemap request returned eight addresses. The new build contained fourteen. An English project page was already reachable, so a successful visit to one page would have missed the mismatch.

That changed the order of my checks. Before comparing Lighthouse reports, I wanted evidence that I was testing the version I had just shipped.

## Keep the work in the build

The portfolio uses Astro’s static output. The title, page description, language links, navigation and structured data are in the HTML. The browser can follow a link to a project before any menu script runs.

The Norsia.GG guide contains a real desktop screenshot. It is wide enough to show a control panel and a clip preview, which is much more detail than most phones need in the first request. The Astro Picture component produces 480, 840 and 1366 pixel variants with AVIF and WebP options and a PNG fallback. The image sits below the opening instructions, so the guide loads it lazily.

I would make a different decision for an image that dominates the first screen. Delaying the largest visible image can work against Largest Contentful Paint.

The mobile menu uses a button with an expanded state. Escape closes it and returns focus. A reduced-motion preference disables the reveal animation. Those behaviours matter even on a page where an automated audit comes back clean.

## Check what actually shipped

I checked the sitemap count, the matching language links and the canonical path. Then I ran mobile and desktop Lighthouse tests against three pages. The reports were captured on 30 December 2026. The numbers below are individual lab runs. They can vary with the test environment.

| Page | Mobile LCP | Desktop LCP | Mobile total blocking time |
| --- | --- | --- | --- |
| Turkish home | 1.0 s | 0.4 s | 0 ms |
| English home | 0.9 s | 0.3 s | 70 ms |
| English Norsia.GG guide | 1.0 s | 0.3 s | 0 ms |

All six runs scored 100 in performance, accessibility, best practices and SEO. The 70 ms result is the number I’d keep watching. If I only saved the category scores, the English and Turkish homepages would look identical.

## What the scores leave open

A lab run doesn’t tell me how quickly a returning player can find a download on a slow connection. It also doesn’t tell me whether a screen reader user understands the pairing instructions. I’d test those tasks separately and compare field data when enough visits are available.

The [source snapshot](https://github.com/Staffi13/Staffi13.github.io/tree/4dc423ecd37f8eb68e237f629619a8a57d900ca4) shows the exact layout and image configuration behind the results. If you repeat the measurements, record the device preset, URL, build and date. A score without those details is hard to use when something changes.
