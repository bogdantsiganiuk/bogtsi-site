# bogtsi-site

Serves bogtsi.xyz: released iPhone apps, free tools and guides, and the complete app legal/support directory via GitHub Pages.

## How it works

This repo **pulls** legal pages; app repos never push here. The “Sync legal pages”
workflow fetches only `pages.json` from the 19 repositories in `apps.json`.
`scripts/build-site.mjs` preserves those 60 HTML pages byte-for-byte and the
legacy root redirects, then renders checked-in marketing content.

`apps.json` is the only product-name/App Store identity registry.
`marketing.json` explicitly lists the marketed products, resources,
one shared `appOrder`, and every public PNG/SVG/CSS asset plus the exact homepage
module `marketing/assets/carousel.mjs`. Product copy lives in
`marketing/apps/<registry-slug>.json`; resources are trusted HTML body fragments
in `marketing/resources/`. Content files themselves are not published.
Source-version/review timestamps are internal provenance, not public freshness claims.

App repos hold no workflow and no secret. Marketing never enters the PAT-backed
fetch. There is no framework, external font, advertising pixel, cookie, form,
recording, or reflection upload. Website-only aggregate Cloudflare Web Analytics
is installed as described below; each app’s privacy policy remains separate.

## Adding an app

Two steps, and **both** are required:

1. Add an entry to `apps.json`: `{ "slug": "<slug>", "name": "<Name>", "repo": "owner/repo" }`.
   The app repo must publish the unscoped pages listed in `pages.json` and any
   entries whose optional `app` field matches its slug, at those exact paths.
   Once the app is released and its identity is verified, add
   `"appStoreId": "<numeric ASC app id>"`. Leave it off while unreleased.
   An ID alone does not market an app: add a product to `marketing.json`, include
   its identity exactly once in `appOrder`, and provide complete released-version
   copy and registered visuals. The renderer rejects unknown/unreleased
   identities, identity overrides, foreign routes, unsafe source paths, duplicate
   outputs, missing/unregistered/foreign visuals, invalid frame profiles, identical
   screenshot pairs, mismatched PNG/SVG dimensions, and unsupported SVG content.
2. **Grant the `APP_REPOS_READ_TOKEN` PAT read access to the new repo.** It is scoped to
   named repositories only — it does *not* cover repos added later.

Miss step 2 and the sync fails closed: `gh api` 404s, `set -e` aborts, nothing is
published. Safe, but the error won't mention the token, so check the scope first.

The PAT is deliberately **not** scoped to "All repositories". This repo is public, so a
leaked token that could read every private repo you own would be a very different
incident from one that can read the app repos it already serves. One minute per app is
the price of that.

## URLs

| URL | Source |
|---|---|
| `/noctura/privacy` | `noctura:docs/legal/privacy-policy.html` |
| `/noctura/terms` | `noctura:docs/legal/terms-of-service.html` |
| `/noctura/support` | `noctura:docs/legal/support.html` |
| `/posture-coach/privacy` | `posture-coach:docs/legal/privacy-policy.html` |
| `/posture-coach/terms` | `posture-coach:docs/legal/terms-of-service.html` |
| `/posture-coach/support` | `posture-coach:docs/legal/support.html` |
| `/ascend/privacy` | `ascend:docs/legal/privacy-policy.html` |
| `/ascend/terms` | `ascend:docs/legal/terms-of-service.html` |
| `/ascend/support` | `ascend:docs/legal/support.html` |
| `/privacy`, `/terms` | redirect to the Noctura pages (the first app onboarded; see `ROOT_APP` in `scripts/build-site.mjs`) |
| `/wageproof/es/privacy` | `wageproof:docs/legal/privacy-policy.es.html` |
| `/wageproof/es/terms` | `wageproof:docs/legal/terms-of-service.es.html` |
| `/wageproof/es/support` | `wageproof:docs/legal/support.es.html` |

An optional `"app": "wageproof"` on a `pages.json` entry limits that route to
Wageproof; entries without `app` remain shared by every listed app. Nested routes
such as `es/privacy` use the same explicit allowlist and are not fetched or
published for other apps. Only HTML is published, never a recursive legal-docs copy.

## Marketing routes and content

The homepage starts with a native horizontal carousel, then gives every marketed
app the same full-size, two-column highlight treatment. A single required
`appOrder` controls both sections and must contain each marketed registry identity
exactly once; missing, duplicate, unknown, and unmarketed
identities fail closed. The obsolete `featured` and `campaigns` fields are rejected.

Each equal-width carousel card shows the app's complete secondary screenshot and
links to its own `#highlight-<registry-slug>` below. The focusable, labelled scroll
region preserves native swipe, trackpad, scrollbar, keyboard, and tab navigation,
visible focus, persistent instructions, and a skip link. Without JavaScript, it
remains a native scrolling list with proximity snap and working app anchors.

The homepage alone loads the dependency-free `marketing/assets/carousel.mjs`.
Initialization reveals native previous/next arrows and a Pause/Play control before
the content in tab order. Arrows stay visible at bounds, where the unavailable
direction is disabled; narrow layouts place them below the full-width viewport.
Rotation moves at 18 CSS pixels per second, stops at the end without wrapping,
and can restart from the beginning with explicit Play. Hover pauses temporarily;
focus entering the carousel, arrow use, pointer/touch, wheel and navigation keys
pause until explicit Play. Play works while its control retains focus. Hidden
pages, offscreen carousels and reduced-motion preferences suppress movement, with
a fresh animation clock on resume. Snap is disabled during automatic mode and
restored for permanent manual mode; native input and links are not intercepted.
No animation frames are continuously scheduled while paused.

All carousel cards share five CSS grid/subgrid rows for the category, app name,
full phone, value caption and action. The copy spans the first two rows as a
subgrid: longer categories enlarge the shared category row, so each app name
starts on the shared second row rather than shifting with its own category.
Longer names enlarge the shared name row rather than pushing down one app's phone.
Phone aspect ratios and mobile viewport width are preserved without fixed header heights, clamped text
or per-app alignment patches. This is a source-level layout change, not a claim
of browser-tested alignment.

Every highlight shows the full introduction, headline, tagline, primary
screenshot, and “Meet” button. Its heading, screenshot, and button link to the
canonical product page. Alternating desktop columns use CSS only; mobile puts
the copy before the screenshot. Each product uses two distinct complete native
captures: one in the carousel and one in its highlight and product page.
`/support/` lists all 19 legal registry entries and their scoped routes,
including Wageproof’s six English/Spanish links.
`/site-privacy/` describes this website, not any app. Root `/privacy` and `/terms`
remain legacy Halcyon redirects.

Product routes are `/voxwarm/`, `/penumbra/`, `/shiver/`, `/dahlia/`,
`/brightwater/`, `/halcyon/`, `/posture-coach/`, `/ascend/`, `/wageproof/`,
`/duskmere/`, and `/maelzel/`. Legal namespaces stay unchanged: Penumbra uses
`/umbra/privacy`, Halcyon uses `/noctura/privacy`, and Duskmere uses
`/reverie/privacy`. No duplicate `/umbra/` marketing page is generated.

The resource directory at `/resources/` lists seven free tools and guides:
tools `/resources/vocal-warm-up/`, `/resources/date-night-ideas/` and
`/resources/how-to-cycle-a-fish-tank/`; guides `/resources/how-to-start-shadow-work/`,
`/resources/cold-shower-plan/`, `/resources/how-to-remember-your-dreams/` and
`/resources/desk-stretch-routine/`. Each manifest entry carries `kind` (`tool` or
`guide`), `appPitch` (one sentence rendered in the app section after the fragment),
`note` (small safety text, rendered last; empty when no real risk), an optional
`script` (exactly `marketing/assets/tools/<slug>.mjs`, registered in `assets`, loaded
only on that page) and optional `redirectFrom` routes. Redirect pages carry a canonical
link and meta refresh to the new URL, are noindex and stay out of the sitemap; the five
retired addresses (`five-minute-vocal-warm-up`, `private-reflection-worksheet`,
`choose-tonight-date-planner`, `shower-habit-log`,
`aquarium-test-maintenance-record`) forward this way. Fragments are body-only HTML:
no `h1`, script, style, frame, form, textarea, link, object, embed, inline handlers or
style attributes; `hidden` and `data-*` are allowed and ids must be unique. Tool modules
are dependency-free ES modules that run only in the browser (tests in `test/tools/`).
Each resource’s required `publishedAt` records its actual content publication
date (`YYYY-MM-DD`), displayed as semantic `time` metadata in the directory and
guide. It is not an app-update date or the product’s internal review timestamp.
New pages have trailing-slash canonicals, unique metadata, and a crawlable
`sitemap.xml` / `robots.txt`. Product structured data takes its identity and
install URL from the registry; it contains no invented prices, offers, ratings,
or reviews. `SoftwareApplication.screenshot` uses the complete original capture;
`image`, Open Graph and social metadata use the framed primary screenshot or
the legacy standalone device render. The publication verifier derives the
exact output allowlist from the registered legal pages, products, resources, and
assets. Arbitrary JavaScript asset paths are rejected. Carousel controls add no
analytics events, storage or collection.

Product `visuals` use the registry slug even where the public route is an alias:

| Role | Registered asset | Use |
|---|---|---|
| `phone`, `secondaryPhone` | `marketing/assets/<registry-slug>-phone.png` and `<registry-slug>-secondary-phone.png` | An official Apple bezel around each of the two captures |
| `device` (legacy) | `marketing/assets/<registry-slug>-device.png` | Standalone device PNG for older product pages |
| `capture` | `marketing/assets/<registry-slug>-capture.png` | Unmodified complete screenshot for the highlight, product page, and structured data |
| `secondaryCapture` | `marketing/assets/<registry-slug>-secondary-capture.png` | A different unmodified complete screenshot for the carousel |
| `illustration` | `marketing/assets/<registry-slug>-art.svg` | Original conceptual art in product how-it-works and the existing resource cards/headers |

All roles require real `width`, `height` and descriptive `alt` metadata. Both
captures require a value `caption`. New framed products use the `phone` pair;
the corresponding raw captures remain available. Do not publish the source
Apple bezel asset. Existing products with only `device` still require a
`frameProfile` (`notch` or `island`) on each capture.

`scripts/marketing-assets.mjs` is a small fail-closed admission boundary:
`VISUAL_FILES` defines the identity filename suffixes and
`validateVisualAsset(bytes, visual, role)` checks PNG signature/IHDR dimensions
or the site's closed static SVG language. The build rejects primary/secondary
captures with identical bytes before publishing. SVG allows only `svg`, `title`, `desc`,
`g`, `path`, `circle`, `ellipse`, `defs`, `linearGradient`, `stop` and `mask`,
with explicit static geometry/color/ARIA attributes, the SVG root namespace and
matching dimensions/viewBox. Unknown tags/attributes, events, style/script,
hrefs, external paint/resources, DTDs, entities and processing instructions fail.
Only resolved local `url(#id)` references are admitted. This is not a
general-purpose SVG sanitizer: unsupported art must not be published.

To update visuals, copy only the approved named assets into `marketing/assets/`,
register each exact role path, and record the actual dimensions, alt text and
capture qualifications in product content. Reuse approved source/export bytes;
never nest a standalone phone PNG inside another phone. Do not copy app
screenshot directories, private provenance, galleries, exports or source trees.
Do not promote draft app features or infer translated UIs from metadata locales.

## Measurement and launch record

Search Console verification is a separate owner-authorized action. No verification
file or tag is currently registered. If a file is chosen later, review and add
its exact public path to the publication contract; never relax the guard.

Cloudflare Web Analytics is installed using the owner-supplied literal module
beacon in `templates/page.html`. Its site token
`b315f78a92b84683a6fe606a1ef1a05a` is intentionally public, not a credential.
The manual embed covers the homepage, product pages, resources, the resource
directory, support directory, and website privacy page. It is absent from the
app-scoped legal/support pages, both legacy redirects, and resource forwarding
pages. No app analytics SDK or app privacy policy changes.

The provider setup uses Cloudflare Web Analytics for `bogtsi.xyz` with this manual
snippet; do not also enable an automatic injection that would duplicate it.
See [Cloudflare’s setup documentation](https://developers.cloudflare.com/web-analytics/get-started/)
and [FAQ](https://developers.cloudflare.com/web-analytics/faq/).
The provider’s current embed uses `type='module'`; no SRI pin is supplied because
the vendor does not offer safe version-pinning for this script.
Aggregate page views, visits, performance, referrers, and device/browser/country
summaries are approximate, not exact unique-person counts. The beacon uses no
cookies, browser storage, or fingerprinting. There are no custom conversion events,
visible counters, or query-string/UTM campaign attribution. Dashboard updates can
be delayed, and blockers or failed requests can undercount visits.
Installation and HTTP delivery do not verify real visitor ingestion; that requires
the owner’s provider dashboard. Do not send synthetic analytics requests as proof.

Until Apple issues real provider/campaign tokens, App Store links are ordinary
`https://apps.apple.com/app/id<verified-id>` links. Do not invent campaign IDs,
add sensitive data to URLs, or install a tracker workaround.
Apple campaign and custom-product-page reporting suppresses data below five
first-time downloads; campaign attribution uses a 24-hour window. Blank data
is not zero, and sub-five-install tests cannot establish precise attribution.

This implementation is not a production-launch record. The publisher must record
the actual website launch timestamp and live URL in the separate ASO keyword
experiment confounder record when deployed, and record teacher/creator outreach
dates/links if it occurs. Do not ascribe subsequent changes to keywords alone.
No app code, SDK, release, or App Store marketing URL change is needed for this site.


## Publishing

Actions → **Sync legal pages** → Run workflow. Also runs daily.

The fetcher uses each app repository's default branch, not an unreleased app
branch or local checkout. Prepare a legal-only source change and approve the
combined app/legal and publisher diffs before merging or publishing new routes.
New language links must not go live before their target pages are available.
The daily workflow can publish merged changes without a manual dispatch: hold
publication while reviewing staged output, then coordinate the approved release.

For visual updates, the integration owner runs the complete tests, build,
publication verifier and HTTP/static smoke checks only after all owned changes
have landed, then reviews and publishes the first eleven-phone rollout before
starting any additional app campaign/resources. Do not open browser pages or
run headless/interactive browser QA for this rollout; use direct image reads,
static inspection and HTTP instead. This website work does not authorize native
builds, captures, EAS releases, App Store changes, spending or outreach.

## Security

This repo is **public** and its workflow holds a token that can read **private**
app repos. Three rules keep that safe. Do not relax them:

1. **Triggers are `workflow_dispatch` + `schedule` only.** Never add
   `pull_request_target`, or a fork PR can exfiltrate the token.
2. **Build copies explicit allowlists only:** `pages.json` for fetched legal HTML
   and `marketing.json` for local marketing publication. Never substitute a glob
   or copy an entire checkout. Private content/metadata never becomes an output.
3. **`scripts/verify-site.mjs` must run before deploy.** Build and verifier share
   `marketingFiles({ apps, marketing })`. Both `expectedFiles(apps, pages, marketing)`
   and `verify({ outDir, apps, pages, marketing })` require the marketing manifest;
   missing or extra files and credential-shaped content fail closed.

The token is `APP_REPOS_READ_TOKEN`: fine-grained, **Contents: Read** only,
scoped to the app repos. It cannot write anything. If it expires the live site
keeps serving; only updates stop.

## Local development

```bash
npm test          # node --test
```

To build locally you need staged sources in `_src/<slug>/<route>.html`, plus the
checked-in marketing content and explicitly registered assets:

```bash
node scripts/build-site.mjs
node scripts/verify-site.mjs
```

The build signature remains `build({ srcDir, outDir, rootDir })`.
`buildMarketing({ rootDir, outDir, apps, marketing })` renders real pages without
fetching app repositories. `scripts/check-live.sh https://bogtsi.xyz` probes
every legal route, legacy redirects, marketing pages and each product’s own App
Store ID, preserving bounded connection/request timeouts and CDN retries.
