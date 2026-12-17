<p class="eyebrow">Report</p>

# Performance scores

I tested the same three templates as in previous cycles: the **home page**, the **offers archive** (`/offers-and-promotions/`) and a **location menu** (`/menu/antigonish/`). The first round ran right after today's plugin updates, while the automatic clean-up was still warming the pages; the second ran after H+L Render Guard had rebuilt the styles and warmed every key page. December 8 figures are included for reference.

## Real-user data (CrUX)

Chrome's field data reflects what actual visitors experienced over the last 28 days. Across the whole site, mobile visitors **pass Core Web Vitals**.

| Metric (mobile, site-wide) | Result | Threshold |
|---|---|---|
| Largest Contentful Paint | **1.7 s** | ≤ 2.5 s |
| Interaction to Next Paint | **78 ms** | ≤ 200 ms |
| Cumulative Layout Shift | **0** | ≤ 0.1 |
| First Contentful Paint | **1.6 s** | ≤ 1.8 s |

<div class="shots">
  <figure class="shot">
    <a href="2026-12-17/assets/pagespeed-menu-mobile.png" target="_blank" rel="noopener"><img src="2026-12-17/assets/pagespeed-menu-mobile.png" alt="PageSpeed menu mobile: 88, Core Web Vitals passed"></a>
    <figcaption><b>Menu · mobile</b> 88 · site-wide Core Web Vitals passed · LCP 1.7 s · INP 78 ms · CLS 0</figcaption>
  </figure>
  <figure class="shot">
    <a href="2026-12-17/assets/home-mobile-live.jpg" target="_blank" rel="noopener"><img src="2026-12-17/assets/home-mobile-live.jpg" alt="Home page on mobile, holiday hero fully rendered"></a>
    <figcaption><b>Home · mobile, live</b> Holiday hero, headline and order buttons rendered for a first-time visitor</figcaption>
  </figure>
</div>

## PageSpeed Insights

Scores are **Performance / Accessibility / Best Practices / SEO**.

| Page | Device | Dec 8 | After the updates | After the rebuild | CLS |
|---|---|---|---|---|---|
| Offers & promotions | Desktop | 99 | 99 / 90 / 100 / 100 | **99** / 90 / 100 / 100 | **0** |
| Menu — Antigonish | Desktop | 99 | 99 / 91 / 100 / 100 | **99** / 91 / 100 / 100 | **0.006** |
| Home | Desktop | 92 | 94 / 91 / 100 / 92 | **94** / 91 / 100 / 92 | **0** |
| Menu — Antigonish | Mobile | 87 | 84 / 87 / 100 / 100 | **88** / 87 / 100 / 100 | **0.012** |
| Offers & promotions | Mobile | 90 | 86 / 88 / 100 / 92 | **87** / 88 / 100 / 92 | **0** |
| Home | Mobile | 65 | 68 / 91 / 100 / 92 | **69** / 91 / 100 / 92 | **0** |

Desktop holds at **94–99** with no layout shift, and blocking time stays at **0–50 ms** on every page and device. The home page's mobile figure reflects its full-width holiday slideshow under Lighthouse's simulated slow 4G; real visitors pass every Core Web Vital.

## GTmetrix — home page

<div class="shots">
  <figure class="shot">
    <a href="2026-12-17/assets/gtmetrix-before.png" target="_blank" rel="noopener"><img src="2026-12-17/assets/gtmetrix-before.png" alt="GTmetrix after the updates: grade B, 81%"></a>
    <figcaption><b>After the updates</b> Dec 17 · Grade B · 81% · CLS 0</figcaption>
  </figure>
  <figure class="shot">
    <a href="2026-12-17/assets/gtmetrix-after.png" target="_blank" rel="noopener"><img src="2026-12-17/assets/gtmetrix-after.png" alt="GTmetrix after the rebuild: grade B, 77%"></a>
    <figcaption><b>After the rebuild</b> Dec 17 · Grade B · 77% · CLS 0</figcaption>
  </figure>
</div>

| Metric | Dec 8 | Dec 17 |
|---|---|---|
| Grade | B | **B** |
| Performance / Structure | 77% / 90% | **76–81% / 90–92%** (three runs) |
| Largest Contentful Paint | 1.7 s | **1.8 – 2.1 s** |
| Total Blocking Time | 200 ms | **106 – 141 ms** |
| Cumulative Layout Shift | 0 | **0** |
| Total page weight | 2.44 MB | **2.19 MB** |
