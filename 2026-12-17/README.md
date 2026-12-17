<p class="eyebrow">Pizza Delight × Hook + Ladder · Web Team</p>

# Web Maintenance Report — December 17, 2026

<div class="band">
  <div><b>Property</b><span>www.pizzadelight.com</span></div>
  <div><b>Window</b><span>Dec 9 – Dec 17, 2026</span></div>
  <div><b>Stack</b><span>WordPress 7.2 · Elementor Pro 4.4.3 · Polylang · JetEngine · MLR Menu Core</span></div>
  <div><b>Hosting</b><span>WPMU DEV · Static Server Cache · Hummingbird Pro · CDN · H+L Render Guard</span></div>
</div>

## Overview

This cycle consolidated the Hummingbird adjustments the team made after December 8, applied the latest Elementor, JetEngine and Rank Math releases, and closed the WordPress items of the SEO fix list. Every template now loads its full, minified stylesheets from the CDN before the first paint, so pages, menus, offers and blog posts render styled for every visitor. H+L Render Guard rebuilt the styles and verified **21 / 21** key pages, desktop PageSpeed holds at **94–99**, and real visitors on mobile **pass Core Web Vitals** across the site.

<div class="cards">
  <div class="card good">
    <h5>Real users · Mobile</h5>
    <div class="big">Passed <small>Core Web Vitals</small></div>
    <span class="delta up">LCP 1.7 s · INP 78 ms · CLS 0</span>
    <p>Site-wide, Chrome UX Report, 28 days</p>
  </div>
  <div class="card good">
    <h5>PageSpeed · Desktop</h5>
    <div class="big">94–99</div>
    <span class="delta up">▲ Home 92 → 94</span>
    <p>Home 94 · Offers 99 · Menu 99 · CLS 0</p>
  </div>
  <div class="card good">
    <h5>PageSpeed · Mobile</h5>
    <div class="big">88 <small>menu · 87 offers</small></div>
    <span class="delta up">▲ Home 65 → 69 · Menu 87 → 88</span>
    <p>Compared with Dec 8</p>
  </div>
  <div class="card good">
    <h5>H+L Render Guard</h5>
    <div class="big">21 / 21 <small>pages fine</small></div>
    <span class="delta up">Styles rebuilt after updates</span>
    <p>0 console errors on key pages</p>
  </div>
</div>

### At a glance

| Area | December 8 | December 17 |
|---|---|---|
| Elementor / Elementor Pro | 4.4.2 | **4.4.3** |
| Styled first paint | Pages, offers, menus | **Every template, blog posts included** |
| PageSpeed desktop · home / offers / menu | 92 / 99 / 99 | **94 / 99 / 99** |
| PageSpeed mobile · home / offers / menu | 65 / 90 / 87 | **69 / 87 / 88** |
| GTmetrix home | B · 77% | **B · 77%** |
| Home page weight (GTmetrix) | 2.44 MB | **2.19 MB** |
| Duplicate meta descriptions | 1 extra per post | **0** |
| Key pages verified | 21 / 21 | **21 / 21** |

> PageSpeed lab scores are simulated (slow 4G, mid-range Android) and vary a few points between runs. Real-user Core Web Vitals are a 28-day rolling average.
