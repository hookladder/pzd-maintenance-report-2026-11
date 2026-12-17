<p class="eyebrow">Pizza Delight × Hook + Ladder · Web Team</p>

# Web Maintenance Report — December 8, 2026

<div class="band">
  <div><b>Property</b><span>www.pizzadelight.com</span></div>
  <div><b>Window</b><span>Nov 26 – Dec 8, 2026</span></div>
  <div><b>Stack</b><span>WordPress 7.2 · Elementor Pro · Polylang · JetEngine · MLR Menu Core</span></div>
  <div><b>Hosting</b><span>WPMU DEV · Static Server Cache · Hummingbird Pro · CDN · H+L Render Guard</span></div>
</div>

## Overview

This cycle kept the site current and built on November's configuration. I updated WordPress to **7.2** along with the plugins that had new releases, refreshed every cache with H+L Render Guard and checked the key pages as a first-time visitor. Mobile lab scores rose sharply since November: the offers page now scores **90** and the menu page **87**, up from 67 and 64. Desktop sits at **92–99**, real visitors **pass Core Web Vitals**, and all 21 key pages render correctly with **0** console errors.

<div class="cards">
  <div class="card good">
    <h5>PageSpeed · Mobile</h5>
    <div class="big">90 <small>offers · 87 menu</small></div>
    <span class="delta up">▲ Offers 67 → 90 · Menu 64 → 87</span>
    <p>Compared with Nov 25</p>
  </div>
  <div class="card good">
    <h5>PageSpeed · Desktop</h5>
    <div class="big">92–99</div>
    <span class="delta up">Home 92 · Offers 99 · Menu 99</span>
    <p>CLS 0 – 0.006 on every template</p>
  </div>
  <div class="card good">
    <h5>Real users · Mobile</h5>
    <div class="big">Passed <small>Core Web Vitals</small></div>
    <span class="delta up">Offers LCP 0.9 s · INP 77 ms · CLS 0</span>
    <p>Home LCP 2.0 s · INP 94 ms · CLS 0</p>
  </div>
  <div class="card good">
    <h5>H+L Render Guard</h5>
    <div class="big">21 / 21 <small>pages fine</small></div>
    <span class="delta up">Caches refreshed and warmed</span>
    <p>No missing styles · 0 console errors</p>
  </div>
</div>

### At a glance

| Area | November 25 | December 8 |
|---|---|---|
| WordPress core | 7.1.5 | **7.2** |
| PageSpeed mobile · home / offers / menu | 53 / 67 / 64 | **65 / 90 / 87** |
| PageSpeed desktop · home / offers / menu | 91 / 99 / 99 | **92 / 99 / 99** |
| GTmetrix home | B · 75% | **B · 77%** |
| Home page weight (GTmetrix) | 3.55 MB | **2.44 MB** |
| Key pages verified | — | **21 / 21** fine |

> PageSpeed lab scores are simulated (slow 4G, mid-range Android) and vary a few points between runs. Real-user Core Web Vitals are a 28-day rolling average.
