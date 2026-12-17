<p class="eyebrow">Technical log</p>

# Hummingbird Pro notes

Hummingbird Pro is the right optimization layer for this site: WPMU DEV, our host, builds it, and it drives the host's static cache and CDN directly. The configuration below favours a correct, fully styled first paint on every template and keeps the Elementor, JetEngine and MLR interface responsive on load. H+L Render Guard covers the points where the tool needs help after updates.

## Current configuration

| Module | Setting |
|---|---|
| Version | Hummingbird Pro **4.1.0** |
| Page caching | Static server · 24-hour lifetime · homepage and updated pages preloaded · purge on update |
| Minify | CSS and JavaScript minified as individual files · combine off for plugin compatibility · fonts off |
| CDN | WPMU DEV CDN on · CSS and JavaScript served from edge servers |
| Critical CSS | On · front page, pages, posts, archives, menu items and the MLR plugin load their full CSS up front |
| Delay JavaScript | Off · plugin and file exclusion lists kept for a future re-enable |
| Text compression | Brotli (HTML, CSS, JS) |

## Tool limitations and how we handle them

| Limitation | How we handle it |
|---|---|
| **Critical CSS is a generic above-the-fold extract.** Templates built from listings or plugin markup can paint incomplete if only the extract loads first. | Every template loads its full stylesheets, minified and served from the CDN, so each page paints fully styled. |
| **The critical CSS generator can stop on an unrelated URL.** In December it failed on a sign-in endpoint (`/oauth/authorize/`). | No template depends on a generated extract, so a failed run has no effect on visitors. |
| **"Load on user interaction" holds CSS until the first tap or scroll.** | It applies only to pages without a full-CSS exclusion; every template is excluded, so no stylesheet waits for an interaction. |
| **Delay JavaScript has no page-builder awareness.** Delaying interface scripts stops sliders, popups, filters and menus from initialising. | Delay JavaScript is off; blocking time stays at 0–50 ms on PageSpeed and real visitors record an INP of 78 ms. |
| **Optimized copies outlive plugin updates.** | H+L Render Guard regenerates Elementor's styles after every update and a rebuild refreshes Hummingbird's files before visitors arrive. |
| **Combining files can change stylesheet order.** Plugins that rely on load order, such as the MLR menu plugin, can render differently once merged. | Files are minified individually and served over HTTP/2, so the extra requests cost little. |
| **Cache lifetime is capped at 24 hours.** | Purges are event-driven through H+L Render Guard, so 24 hours is enough for this content. |
