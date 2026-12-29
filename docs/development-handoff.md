# Development handoff — December 28, 2026

- Current milestone: public staging homepage published and browser-qualified.
- Branch: `codex/staging-editorial-refinement`; previous checkpoint `d1264cd`.
- Homepage **4640** is the static front page: https://oxygen.pmtparty.com/.
- Inquiry **4662**: https://oxygen.pmtparty.com/event-form/. Owner approved public
  synthetic testing of existing form **13**; form **3** remains unchanged.
- Site and page noindex active; independent mail containment remains active;
  form 13 has only confirmation action **4684**. No live notifications/payments.
- Current verified runtime: WP 7.2, PHP 8.5.14, Oxygen 6.2.5, OxyMade 1.5.0,
  Breakdance Oxygen add-ons 1.1.0, Formidable 7.3/Pro 7.0.1, PMT Mail 1.1.0,
  PMT SEO 0.6.0 audit mode. Local Oxygen reference is older (6.2.3).
- Fixed stale visitor CSS by clearing WP Fastest Cache's combined CSS/JS cache.
  Added main landmarks, canonical staging navigation, public test notice, email
  contact link, clean titles/SEO descriptions and appropriately sized logo.
- Native labels persisted on all affected pages/components. No global design
  resets, plugin modifications, source form changes or production writes.
- Brave desktop/tablet/mobile checks, axe scans, native previews, synthetic entries
  **77/78**, hidden fulfillment clearing, protected upload **4724** access tests
  passed. CAPTCHA initially rejected the prolonged mobile Edit flow; normal retry
  saved once. Upload Summary displays a protected-file notice to anonymous users.
- Detailed evidence, backup hashes, rollback and next steps:
  [publication record](staging-publication-2026-12-28.md).
- Local evidence: ignored `test-results/homepage-publication/`; configuration
  snapshots remain private/off-webroot. Git is not a layout/database backup.
- Next: owner review, human CAPTCHA/Back/Edit testing, supported protected-upload
  Summary UX, production backup/migration and notification qualification. Actual
  production migration requires separate authorization. Do not restart homepage
  or form design work, resume Mail Manager development, or enable business mail.
