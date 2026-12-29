# Public staging homepage milestone — December 28, 2026

## Outcome and authority

- Homepage **4640**: https://oxygen.pmtparty.com/ — published, static front page.
- Inquiry page **4662**: https://oxygen.pmtparty.com/event-form/ — published.
- Formidable **13** (`pmt-event-inquiry-staging`): public synthetic testing only.
- Owner explicitly approved homepage publication and separately approved public
  access to the existing inquiry page/form with notifications/payments disabled.
- Production, DNS, payment settings, original form 3, customer records, and
  unrelated pages were not modified. Existing alternative draft 4691 remains.
- Branch: `codex/staging-editorial-refinement`; starting commit `d1264cd`.

Publication began December 21 and qualification resumed December 28 after an
interruption. Current state was reread before continuing; actions were not
blindly repeated.

## Verified environment

| System | Installed December 28 |
| --- | --- |
| WordPress | 7.2 |
| PHP | 8.5.14 |
| Oxygen | 6.2.5 |
| OxyMade | 1.5.0 |
| Breakdance Elements / Forms / WooCommerce for Oxygen | 1.1.0 each |
| Formidable / Pro | 7.3 / 7.0.1 |
| PMT Mail Manager | 1.1.0 |
| PMT SEO Manager | 0.6.0, audit mode |

The MCP connection's home/site URL was verified as oxygen.pmtparty.com.
Local read-only references contain Oxygen 6.2.3 and the three 1.1.0 add-ons.
Oxygen was 6.2.3 and Formidable 7.1.1 at the December 21 checkpoint; they were
updated independently before resumption. Current native schemas/instructions
were consulted. Premium plugin sources were not modified or committed.

## Changes implemented

1. Set `show_on_front=page`, `page_on_front=4640`, and published homepage 4640.
2. Set `blog_public=0` before publication. Both pages also have explicit Yoast
   noindex overrides. Production indexing settings were not touched.
3. Replaced administrator preview links in the homepage and components 4642,
   4645 and 4648 with root/section URLs and `/event-form/` on staging.
4. Cleaned public WordPress titles and set accurate page SEO titles/descriptions
   through the active Yoast abilities. PMT SEO remains in audit mode. Homepage
   schema uses WebPage, WebSite and Organization; no invented reviews or awards.
5. Changed footer navigation's accessible label from “Explore this draft” to
   “Explore PMT”; added the business communication email link. The website sender
   identity was not substituted for the business contact address.
6. Added native main-content Containers: homepage element **240**, inquiry
   element **143**. Existing sections moved inside them, leaving header/footer
   outside. Reused the existing frame class; no new stylesheet or global reset.
7. Kept every authored element labeled. Final native tree checks: 139 homepage
   elements, 44 inquiry elements, 23 navigation, 6 CTA and 24 footer elements;
   none lacked a friendly Structure label. Classes and component references remain.
8. Navigation logo now uses its existing 300 × 214 medium asset without the
   overly broad responsive source selection that downloaded the 1536px logo.
   Hero retains high fetch priority; portfolio/service photography remains lazy.
9. Published inquiry 4662 and removed only form 13's login visibility restriction
   through native Formidable administration (MCP update-form does not expose
   the top-level `logged_in` setting). Upload access remains administrator-only.
10. Added clear fictional-data/test-only guidance above the form. Kept native
    Shortcode embed, approved style 4685, Summary/Edit, all fields and conditions.

The Formidable settings save normalized field HTML line endings and added
default post/taxonomy mapping option keys. A comparison of all 89 field records
found no other differences: question content, choices, defaults, required flags,
conditional rules and field ordering were preserved. No forms were duplicated.

### Visitor styling defect resolved

The anonymous page initially lacked brand fonts, colors and spacing. Saved
Oxygen variables and the generated `variables.css` contained the correct values,
but WP Fastest Cache's combined visitor CSS did not. Clearing **Cache and Minified
CSS/JS** through its native administration rebuilt the combined files and restored
the design. This establishes stale combined assets as the observed failure;
it does not establish which earlier event originally caused the stale cache.
No cache settings, OxyMade classes, global variables or plugin activation changed.
Cache was refreshed again after the final layout/logo changes.

## Preserved design and assets

Cormorant Garamond and DM Sans; paper `#f7f3ed`, warm white `#fffdf9`, charcoal
`#24211f`, muted `#625a53`, wine `#7c2635`, brass `#88734e`, border `#d8cfc4`.
Existing fluid section spacing 64–128px and gutters 24–88px remain.

Reused the existing PMT logo, Atlantis Yacht hero, wedding reception, Sweet 16,
teddy-bear baby shower, corporate-event graphic, candlelight celebration,
wedding staircase, engagement backdrop and rose-cut invitation photography.
No stock/generated event photographs or fabricated testimonials were added.
Birthday/custom décor cards intentionally remain text-led within the existing
mixed card layout. The corporate graphic includes promotional text; a clean
original photograph would improve it. Higher-resolution Sweet 16 imagery,
additional birthday/custom-product photos and owner-approved testimonials are
useful next content improvements, not invented substitutes.

## Verification

| Check | Result |
| --- | --- |
| Anonymous homepage and inquiry HTTP responses | 200 |
| Static front page and published statuses | Verified through WordPress |
| Search indexing | `blog_public=0`; both HTML robots tags `noindex, nofollow`; robots.txt `Disallow: /` |
| Preview URLs / production inquiry URLs in authored trees | None |
| Homepage section anchors | All resolve |
| Existing production privacy/terms links | Read-only HTTP 200 checks; retained deliberately |
| Images after scrolling through lazy content | All 10 load, with alt text |
| Responsive widths | 1440, 768, 390 and 320px; no horizontal overflow |
| Mobile menu | Native details opens by keyboard; seven working menu links |
| Header, hero, services, portfolio, process, footer | Desktop/tablet/mobile screenshot inspection completed |
| Automated accessibility | No axe WCAG 2 A/AA, 2.1 AA or best-practice violations on final homepage/inquiry first stage, desktop and 390px mobile |
| Guest administration UI | WordPress toolbar and Hostinger Agent absent |
| JavaScript / missing network assets | No page errors or HTTP asset failures in final monitored page loads |
| Native Oxygen previews | Both render; one main landmark each; no preview links |
| Persisted Structure labels | Verified through fresh native tree reads |
| Form action safety | Only confirmation action 4684; no email, payment, spreadsheet or webhook action |
| Mail isolation | Independent staging containment true; network permission false |

Synthetic browser submissions, searched only by their exact synthetic address:

- **Entry 77, products-only desktop:** custom banner, design guidance, undecided
  deadline, no installation, pickup, under-$250 budget. Four-stage route, required
  contact validation, native review labels and confirmation passed. Stored event
  dates/times and venue fields remained blank. Fulfillment stored its legacy
  pickup value while displaying “Pickup by arrangement.”
- **Entry 78, mixed mobile:** wedding with date not yet set, balloons and banners,
  initially delivery/no setup, then switched to installation. Five-stage route,
  indoor venue, uncertain setup complexity, pending approval, acknowledgement,
  native Edit navigation and retained answers passed. The saved fulfillment
  field is empty after the installation change. Protected synthetic PNG stored.
- The longer mixed Edit/review sequence initially received “The CAPTCHA was not
  entered correctly.” A normal second submit succeeded and created one entry.
  No CAPTCHA configuration was changed or bypassed. The precise cause is not
  established; human testing of prolonged/Back/Edit submissions is required
  before production acceptance.
- Synthetic attachment **4724**: protected Formidable route returned **403** to
  the anonymous submitter and **200 image/png** to an administrator. Its raw
  uploads URL also returned **403** anonymously. No customer files were accessed.
- Native Summary shows “Oops! That file is protected” for the anonymous uploader.
  Protection is functioning, but the review wording/preview needs a supported
  Formidable UX decision before production; do not relax file permissions merely
  to show a thumbnail.

The desktop browser observation after final cache regeneration recorded LCP
624ms, DOMContentLoaded 516ms, load 617ms, CLS approximately 0.00083. This is one
unthrottled local Brave/Chromium 159 observation with potentially warm caches,
not a Lighthouse score, field Core Web Vitals claim, or mobile speed guarantee.

Screenshots and `verification.json` are local, ignored artifacts under
`test-results/homepage-publication/`, including `desktop-final-full.png`,
`tablet-final-full.png`, `mobile-final-full.png`, `inquiry-desktop.png`,
`inquiry-mobile.png` and `mobile-form-confirmation.png`. Full-page captures were
made after scrolling so deferred photographs loaded. No browser credentials,
customer data or premium source files are included in the Git record.

### Limits of qualification

- This pass did not repeat an authenticated Oxygen editor save/reopen or resolve
  the older Oxygen Doctor/OxyMade warning. Native tree persistence and rendering
  were verified; do not describe that as a new visual-editor repair certification.
- `wp-content/debug.log` was absent. No full hosting PHP log review was available;
  successful rendering/API operations are not proof of an empty server error log.
- Automated axe coverage is supplemented by visual and keyboard checks, not a
  complete assistive-technology audit. Actual iOS/Safari and Android testing,
  extended spam/CAPTCHA testing, and throttled cold-cache performance remain.
- Yoast omits canonical tags on these noindex pages. Schema URLs correctly use
  staging. Verify production canonical output after authorized indexing changes.
- External Instagram/TikTok destinations were preserved, not interaction-tested.

## Backup and rollback

Verified scoped snapshots outside the web root in the site's private backup
directory `.pmt-site-private` (not in Git):

| Snapshot | SHA-256 |
| --- | --- |
| `homepage-before-publication-20261221-233132.bin` | `fd54746d2c3a25dd8d76b3fac3def9a81bd37e194de4e8bd615ac2ac31d2eb70` |
| `homepage-accessibility-20261228.bin` | `c549e53cd7e6fd93aec8c4344876ede2d760c32a825ddacbfd3ac5926afe5498` |

The first captures affected posts/meta (4640, 4662, 4642, 4645, 4648) and front-page
/indexing options. The second captures pages 4640/4662 immediately before main
landmark changes. Serialized readback equality and hashes were verified; files
have 0600 permissions. These are scoped layout/settings snapshots, not a whole
database or media backup. A live restoration was not performed.

Form/access/action settings are also stored locally in ignored private snapshots
from December 21 and 28. Roll back visibility by checking native “Limit form
visibility to” Administrator; retain upload protection and action 4684. Pages can
return to draft using native Oxygen status tools. Restore only affected layout
changes using the saved native tree/state and current supported APIs, after
checking for newer edits. Revert the new main wrappers by moving their original
children back in order, then removing the empty wrappers. Revert link/metadata
changes individually if necessary. Purge derived cache afterward. Keep staging
noindex even if reverting the older snapshot's formerly indexable value. Never
overwrite the database or delete intervening form submissions to undo this work.

## Prioritized production migration checklist

1. **Owner acceptance and recovery:** approve this staging design, resolve the
   CAPTCHA/review-image UX items, confirm image publication rights, verify a fresh
   production backup and independent hosting recovery, and authorize the exact
   migration/transport plan. No production switch is authorized by this milestone.
2. **Real inquiry operation:** deliberately configure and test the intended
   notifications/recipients, source attribution, spam protection, privacy wording,
   secure uploads and entry access. Coordinate PMT Mail's separately approved
   production transport; never simply remove cloned-staging containment.
3. **Supported layout/content promotion:** transfer Oxygen pages/components,
   editorial classes/variables/fonts, approved media, Formidable form/style/actions,
   and necessary plugin versions using version-supported exports/imports. Map IDs
   and shortcode references. Preserve existing production records/forms/settings;
   do not replace the production database with the staging clone.
4. **Domain/SEO readiness:** replace hard-coded oxygen.pmtparty.com links/media and
   schema references using a reviewed, serialization-aware migration; recheck menu
   anchors, inquiry URL, social metadata, legal links and redirects. Choose one SEO
   output authority; PMT SEO is currently audit-only alongside Yoast. After approval
   remove both page noindex overrides and the site-wide noindex setting on
   production only, verify self-canonicals, schema, robots and sitemap. Staging stays
   noindex. Do not copy environment flags or private credentials indiscriminately.
5. **Final acceptance:** regenerate Oxygen/cache assets after promotion, verify
   anonymous rendering and full inquiry submissions on desktop and real mobile
   devices, test email receipt, inspect hosting logs, run cold-cache performance
   checks, and confirm rollback. Preserve the older production transport until the
   replacement is qualified under its own authorization.

**Assessment:** the public staging homepage is finished and reviewable, and the
existing inquiry is a functioning isolated test workflow. The foundation is ready
for migration planning/owner acceptance; an immediate unrestricted production
launch is not yet qualified because business notifications, migration recovery,
production SEO activation and the documented form UX checks remain.
