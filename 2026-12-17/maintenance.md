<p class="eyebrow">Technical log</p>

# Maintenance log

| # | Task | Result |
|---|---|---|
| 1 | Hummingbird adjustments by the team (Dec 9 – 10) | Delay JavaScript off · full CSS up front on every template |
| 2 | Styled first paint for blog posts (Dec 15) | Posts added to the critical CSS exclusions · **0** delayed stylesheets |
| 3 | SEO fix list, WordPress items (Dec 15) | Duplicate meta descriptions removed · test pages unpublished · noindex where needed |
| 4 | Plugin updates (Dec 17) | Elementor, Elementor Pro, JetEngine, JetPopup, JetSmartFilters, Rank Math |
| 5 | Style rebuild with H+L Render Guard | **21 / 21** pages fine · 1 fixed during the run |
| 6 | Front-end check as a visitor | 6 key pages · cache **HIT** · **0** console errors |

## 1. Hummingbird adjustments

Between December 9 and 10 the team fine-tuned Hummingbird after testing the interface with the MLR menu plugin and the holiday campaign. The resulting configuration:

| Setting | December 8 | December 17 |
|---|---|---|
| Delay JavaScript | On, plugin and file exclusions | **Off** (exclusion lists kept) |
| Critical CSS | Pages, archives and menu items load full CSS | **Front page, pages, posts, archives and menu items load full CSS** |
| Minify · CDN · compression | Individual files · on · Brotli | Unchanged |

With every template loading its full CSS up front, no stylesheet waits for an interaction and the site paints fully styled for every visitor and crawler. The holiday carousel images and the Google Tag Manager snippet were also refreshed on December 9.

## 2. Blog posts

On December 15 the critical CSS generator stopped on a sign-in endpoint (`/oauth/authorize/`), which left blog posts without an extract while their stylesheets waited for the first interaction. Adding posts to the critical CSS exclusions made them load their full CSS up front; the posts now paint fully styled with **0** delayed stylesheets.

## 3. SEO clean-up

| Item | Fix |
|---|---|
| Two meta descriptions per post | Hello Elementor's own description tag disabled; Rank Math's tag is the only one |
| Test menu pages (EN / FR) | Unpublished |
| Campaign landing page | `noindex, nofollow` |
| Holiday Bundle detail pages (EN / FR) | `noindex` (the offer cards link to online ordering) |
| Find a restaurant pages (EN / FR) | `noindex` (both redirect to the locations site) |

## 4. Updates

| Component | From | To |
|---|---|---|
| Elementor / Elementor Pro | 4.4.2 | **4.4.3** |
| JetEngine | 3.9.2 | **3.9.3.1** |
| JetPopup | 2.2.3.5 | **2.2.4** |
| JetSmartFilters | 3.9.0 | **3.9.1** |
| Rank Math SEO | 1.0.283 | **1.0.285** |
| H+L Render Guard | 1.5.1 | **1.6.2** |
| Wordfence Security | 9.2.0 | **9.2.1** |
| Smush Pro | 4.4.0 | **4.4.1** |
| WPMU DEV Dashboard | 5.0.3 | **5.0.4** |

WordPress stays on **7.2** and JetGridBuilder was removed. No updates are pending.

## 5. Style rebuild

After the updates, H+L Render Guard ran its automatic clean-up (Elementor styles regenerated, hosting cache and Hummingbird cleared, key pages warmed). I then ran **Rebuild styles**: it flushed the object cache, regenerated every Elementor stylesheet, purged the hosting cache, the CDN and Hummingbird, warmed the 21 key pages and verified them. One page with a missing stylesheet was fixed during the run.

<div class="shots single">
  <figure class="shot">
    <a href="2026-12-17/assets/render-guard-rebuild.png" target="_blank" rel="noopener"><img src="2026-12-17/assets/render-guard-rebuild.png" alt="H+L Render Guard: all 21 pages fine, 1 fixed on the way"></a>
    <figcaption><b>Tools → Render Guard</b> Rebuild finished · all 21 pages fine · 1 fixed on the way</figcaption>
  </figure>
</div>

## 6. Front-end check

I loaded the home page (EN and FR), the offers page, a location menu, About Us and a blog post in a clean browser at mobile (390 px) and desktop (1440 px) widths, as a first-time visitor.

| Check | Result |
|---|---|
| Pages answering | **6 / 6** · HTTP 200 · cache HIT |
| Elementor frontend and hero sliders | Initialised on load |
| Delayed stylesheets | **0** on every page |
| Console errors | **0** |
