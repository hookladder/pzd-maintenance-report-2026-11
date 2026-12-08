<p class="eyebrow">Report</p>

# Performance scores

I tested the same three templates as in November: the **home page**, the **offers archive** (`/offers-and-promotions/`) and a **location menu** (`/menu/antigonish/`). The first round ran right after the December updates; the second ran after H+L Render Guard had refreshed every cache and warmed the pages again. November's final figures (Nov 25) are included for reference.

## Real-user data (CrUX)

Chrome's field data reflects what actual visitors experienced over the last 28 days. Both pages below **pass Core Web Vitals on mobile**.

| Metric (mobile) | Home | Offers | Threshold |
|---|---|---|---|
| Largest Contentful Paint | **2.0 s** | **0.9 s** | ≤ 2.5 s |
| Interaction to Next Paint | **94 ms** | **77 ms** | ≤ 200 ms |
| Cumulative Layout Shift | **0** | **0** | ≤ 0.1 |
| Time to First Byte | **0.4 s** | **0.3 s** | ≤ 0.8 s |

## PageSpeed Insights

Scores are **Performance / Accessibility / Best Practices / SEO**.

| Page | Device | Nov 25 | After the updates | After the refresh | CLS |
|---|---|---|---|---|---|
| Offers & promotions | Desktop | 99 | 99 / 89 / 100 / 100 | **99** / 89 / 100 / 100 | **0** |
| Menu — Antigonish | Desktop | 99 | 100 / 90 / 100 / 100 | **99** / 90 / 100 / 100 | **0.006** |
| Home | Desktop | 91 | 94 / 90 / 100 / 92 | **92** / 90 / 100 / 92 | **0** |
| Offers & promotions | Mobile | 67 | 92 / 87 / 100 / 92 | **90** / 87 / 100 / 92 | **0** |
| Menu — Antigonish | Mobile | 64 | 90 / 87 / 100 / 100 | **87** / 87 / 100 / 100 | **0.012** |
| Home | Mobile | 53 | 68 / 91 / 100 / 92 | **65** / 91 / 100 / 92 | **0** |

<div class="shots">
  <figure class="shot">
    <a href="2026-12/assets/pagespeed-offers-mobile.png" target="_blank" rel="noopener"><img src="2026-12/assets/pagespeed-offers-mobile.png" alt="PageSpeed offers mobile: 90"></a>
    <figcaption><b>Offers · mobile</b> 90 · TBT 40 ms · CLS 0 · Core Web Vitals passed</figcaption>
  </figure>
  <figure class="shot">
    <a href="2026-12/assets/home-mobile-live.jpg" target="_blank" rel="noopener"><img src="2026-12/assets/home-mobile-live.jpg" alt="Home page on mobile, hero fully rendered"></a>
    <figcaption><b>Home · mobile, live</b> Hero, headline and order button rendered for a first-time visitor</figcaption>
  </figure>
</div>

Mobile scores on the offers and menu templates rose by more than 20 points since November, and desktop holds at **92–99** with no layout shift. The home page's mobile figure reflects its full-width hero slideshow and the scripts behind the location finder and popups, which run on load so the interface responds immediately; Lighthouse's simulated slow 4G weighs both against the score, while real visitors pass every Core Web Vital.

## GTmetrix — home page

<div class="shots">
  <figure class="shot">
    <a href="2026-12/assets/gtmetrix-before.png" target="_blank" rel="noopener"><img src="2026-12/assets/gtmetrix-before.png" alt="GTmetrix after the updates: grade C, 69%"></a>
    <figcaption><b>After the updates</b> Dec 8 · Grade C · 69% · TBT 314 ms</figcaption>
  </figure>
  <figure class="shot">
    <a href="2026-12/assets/gtmetrix-after.png" target="_blank" rel="noopener"><img src="2026-12/assets/gtmetrix-after.png" alt="GTmetrix after the refresh: grade B, 77%"></a>
    <figcaption><b>After the refresh</b> Dec 8 · Grade B · 77% · CLS 0</figcaption>
  </figure>
</div>

| Metric | Nov 25 | After the updates | After the refresh |
|---|---|---|---|
| Grade | B | C | **B** |
| Performance / Structure | 75% / 89% | 69% / 92% | **77% / 90%** |
| Largest Contentful Paint | — | 1.8 s | **1.7 s** |
| Total Blocking Time | — | 314 ms | **200 ms** |
| Cumulative Layout Shift | 0 | 0 | **0** |
| Total page weight | 3.55 MB | 2.46 MB | **2.44 MB** |
