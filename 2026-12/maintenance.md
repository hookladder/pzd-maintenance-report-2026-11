<p class="eyebrow">Technical log</p>

# Maintenance log

| # | Task | Result |
|---|---|---|
| 1 | WordPress core and plugin updates | WordPress **7.2** · all 24 active plugins current |
| 2 | Automatic clean-up after the updates | Elementor styles regenerated · **15 pages fine** |
| 3 | Cache refresh with H+L Render Guard | Page, hosting and CDN caches purged and warmed · **21 pages fine** |
| 4 | Front-end check as a visitor | 6 key pages · **0** console errors |

## 1. Updates

| Component | From | To |
|---|---|---|
| WordPress | 7.1.5 | **7.2** |
| Hummingbird Pro | 4.0.3 | **4.1.0** |
| MLR Menu Core | 1.6.6 | **1.7.4** |
| H+L Render Guard | 1.4.0 | **1.5.1** |
| Wordfence Security | 9.1.1 | **9.2.0** |
| JetEngine | 3.9.1.2 | **3.9.2** |
| JetSmartFilters | 3.8.7 | **3.9.0** |
| JetPopup | 2.2.3.4 | **2.2.3.5** |
| Happy Elementor Addons / Pro | 3.53.0 / 4.4.0 | **3.54.1 / 4.5.1** |
| Polylang / Connect Polylang for Elementor | 3.9.2 / 2.5.5 | **3.9.3 / 2.6.0** |
| Smash Balloon Instagram Feed | 6.17.0 | **6.17.2** |
| Web Accessibility by accessiBe | 2.13 | **2.14** |
| Angie | 1.1.19 | **1.1.20** |
| Simple History | 5.36.0 | **5.38.0** |
| All-in-One WP Migration | 7.113 | **7.114** |

Elementor and Elementor Pro stay on **4.4.2**. No updates are pending.

## 2. Automatic clean-up

H+L Render Guard detects plugin and core updates. Right after this batch it regenerated Elementor's styles and checked 15 pages a few minutes later. All of them loaded correctly.

## 3. Cache refresh

I ran **Refresh pages** in H+L Render Guard. It flushed the object cache, purged the WPMU DEV static server cache, the CDN and Hummingbird, visited the 21 key pages (EN and FR) to warm them, waited for Hummingbird to rebuild its files and then verified each page: every page answered, every stylesheet loaded as CSS and no plugin styles were missing.

<div class="shots single">
  <figure class="shot">
    <a href="2026-12/assets/render-guard-refresh.png" target="_blank" rel="noopener"><img src="2026-12/assets/render-guard-refresh.png" alt="H+L Render Guard: all 21 pages fine"></a>
    <figcaption><b>Tools → Render Guard</b> Refresh finished · all 21 pages fine · no missing styles · health monitor 15 / 15 fine</figcaption>
  </figure>
</div>

## 4. Front-end check

I loaded the home page (EN and FR), the offers page, a location menu, About Us and a blog post in a clean browser at mobile (390 px) and desktop (1440 px) widths, as a first-time visitor.

| Check | Result |
|---|---|
| Pages answering | **6 / 6** · HTTP 200 |
| Elementor frontend and hero sliders | Initialised on load |
| Console errors | **0** |
| Header, hero and order buttons | Rendered on first paint |
