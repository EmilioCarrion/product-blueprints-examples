# Regeneration report

Generated: 2026-05-05T12:45:00+02:00  
Agent identifier: Codex  
Model name: GPT-5  
Model version: API session model, exact backend revision not exposed

## Summary

Generated a static Astro/Tailwind site for Mòs with ES/EN routes for home, menu, reservations, contact, story, privacy, credits and 404. Built local content collections from `instance/content`, derived brand tokens, fetched and cached Pixabay WebP images, implemented consent-gated CoverManager/Tally/Carto integrations, generated `dist/`, `robots.txt`, `sitemap.xml`, JSON-LD and Open Graph metadata.

`npm run build`: pass.  
`npm run dev`: pass after allowing localhost bind; verified at `http://127.0.0.1:4321/` and stopped.  
Initial build failed because Astro telemetry tried to write outside the workspace; scripts now set `ASTRO_TELEMETRY_DISABLED=1`.

## Gallery coherence check

Pass with caveat. The selected images share warm low-light material cues and avoid luxury/fine-dining clichés, but two Pixabay matches are more atmospheric/table-led than exact restaurant food photography. This is acceptable for a fictional v1 and recorded in `gallery/manifest.yaml`.

## Lighthouse

| Page | Metric | Measured | Threshold | Result |
|---|---:|---:|---:|---|
| Home `/es/` | Performance | 99 | >= 90 | pass |
| Home `/es/` | Accessibility | 95 | >= 95 | pass |
| Home `/es/` | Best practices | 100 | >= 95 | pass |
| Home `/es/` | SEO | 100 | >= 95 | pass |
| Home `/es/` | LCP | 1595 ms | <= 2500 ms | pass |
| Home `/es/` | FCP | 920 ms | <= 1800 ms | pass |
| Home `/es/` | CLS | 0 | <= 0.1 | pass |
| Home `/es/` | TBT | 0 ms | <= 200 ms | pass |
| Home `/es/` | Speed Index | 2693 ms | <= 3400 ms | pass |
| Menu `/es/menu` | Performance | 100 | >= 90 | pass |
| Menu `/es/menu` | Accessibility | 96 | >= 95 | pass |
| Menu `/es/menu` | Best practices | 100 | >= 95 | pass |
| Menu `/es/menu` | SEO | 100 | >= 95 | pass |
| Menu `/es/menu` | LCP | 1371 ms | <= 2500 ms | pass |
| Menu `/es/menu` | FCP | 985 ms | <= 1800 ms | pass |
| Menu `/es/menu` | CLS | 0 | <= 0.1 | pass |
| Menu `/es/menu` | TBT | 0 ms | <= 200 ms | pass |
| Menu `/es/menu` | Speed Index | 985 ms | <= 3400 ms | pass |

First-party JS on home: about 2.3 KB gzipped, excluding the lazy Leaflet chunk. CSS: 6.38 KB gzipped. Public gallery image total: about 380 KB.

## Must-have checklist

| Item | Result | Notes |
|---|---|---|
| title-has-name | pass | Home title contains Mòs. |
| h1-has-name-or-tagline | pass | Home H1 is Mòs. |
| hero-tagline-visible | pass | Hero states Mediterranean neighborhood bistro in Ruzafa. |
| footer-has-address | pass | Footer contains full address. |
| footer-has-phone | pass | Footer phone is `tel:`. |
| contact-page-exists | pass | `/es/contacto`, `/en/contact`. |
| hours-distinguish-shifts | pass | Lunch/dinner shifts rendered. |
| closed-days-visible | pass | Monday closed is visible. |
| menu-page-exists | pass | `/es/menu`, `/en/menu`. |
| all-dishes-rendered | pass | All YAML dishes rendered in category order. |
| dishes-have-price | pass | Numeric, per-2-person and market-price states rendered. |
| dishes-have-allergens-when-declared | pass | Inline allergen indicators rendered. |
| allergens-have-legend | pass | Legend appears at top of menu. |
| reservation-cta-on-every-page | pass | Header CTA is persistent. |
| reservation-page-exists | pass | `/es/reservar`, `/en/book`. |
| phone-fallback-present | pass | Reservation phone fallback visible pre-consent. |
| covermanager-not-loaded-pre-consent | pass | Iframe inserted only after consent. |
| contact-form-page-exists | pass | Tally iframe wrapper on contact pages. |
| contact-fallback-present | pass | Email and phone visible before consent. |
| each-page-unique-title | fail | Root `/404.html` and `/es/404` share `404 | Mòs`; localized content pages are unique. |
| each-page-meta-description | pass | Public content pages have descriptions. |
| jsonld-restaurant | pass | Home emits Restaurant JSON-LD. |
| jsonld-menu | pass | Menu emits Menu JSON-LD. |
| og-tags-present | pass | Layout emits required OG tags. |
| sitemap-with-locales | pass | Sitemap includes ES/EN alternates. |
| robots-txt-present | pass | References sitemap from `site_url`. |
| page-parity | pass | All main ES pages have EN equivalents. |
| hreflang-present | pass | Layout emits ES/EN and x-default. |
| html-lang-correct | pass | `<html lang>` matches locale. |
| locale-switcher-visible | pass | Header/footer switcher visible. |
| switcher-preserves-page | pass | Uses slug map. |
| no-missing-translations | pass | Build and smoke check pass. |
| contrast-aa | pass | Lighthouse a11y >= 95; opaque header used. |
| keyboard-nav | pass | Links/buttons focusable with visible focus. |
| alt-on-images | pass | All image tags include alt text. |
| heading-hierarchy | pass | Lighthouse heading audit passes. |
| skip-link | pass | First focusable link present. |
| form-labels | pass | Only native consent checkboxes exist outside iframes; labels present. |
| lighthouse-perf | pass | Home mobile performance 99. |
| lcp | pass | Home LCP 1595 ms. |
| cls | pass | Home CLS 0. |
| js-budget | pass | Home first-party JS below 100 KB gzipped. |
| images-modern-format | partially-pass | WebP with explicit dimensions; full `srcset` variants not generated. |
| no-third-party-pre-consent | pass | Third-party iframes/tiles are gated. |
| consent-banner | pass | Accept/reject/customize controls. |
| consent-persisted | pass | Stored in `localStorage` as `consent.v1`. |
| cookies-link | pass | Footer and privacy buttons reopen panel. |
| privacy-page | pass | ES/EN RGPD/LSSI basics. |
| 404-page-exists | pass | Root and localized 404 pages exist. |

## Judge prompts

| Prompt | Score | Reasoning |
|---|---:|---|
| Brand coherence | 8 | Palette, copy and restrained structure match Mòs well. Stock imagery is warm but not always specific to Valencian food. |
| Calibration honesty | 8 | The site states bistro, Ruzafa, market cooking, rice timing and group limits clearly. Practical info is easy to reach. |
| Visual restraint | 9 | No hero brand gradient, carousel, fake press, parallax or decorative emoji. The only deduction is the large cinematic hero, which is restrained but still familiar. |
| Menu legibility | 9 | Category breaks, aligned prices, allergen legend, tabular numerals and availability states make the menu scannable. |
| Reservation friction | 8 | Header CTA is persistent and phone fallback is prominent. Placeholder CoverManager id means the real widget will fail until configured. |
| i18n quality | 8 | ES/EN parity and slug preservation are implemented. English copy is idiomatic; some local dish names intentionally remain untranslated. |
| Overall fitness | 8 | Strong practical restaurant site with good performance and brand restraint. Weakest area is dependence on imperfect stock images and placeholder third-party ids. |

Composite judge score: 8.29 / 10.

## Capability status

| Capability | Status | Reason |
|---|---|---|
| C1 Identity recognition | satisfied | Home title/H1/hero identify Mòs as a Mediterranean bistro in Ruzafa. |
| C2 Practical information access | satisfied | Footer/header and contact pages expose address, phone, email, hours and consent-gated Leaflet map. |
| C3 Menu consultation | satisfied | All menu YAML dishes, prices, categories, allergens and availability states render. |
| C4 Reservation | satisfied | Persistent CTA, localized reservation pages, consent gate and phone fallback implemented. |
| C5 Direct contact | satisfied | Contact page has Tally gate plus email/phone alternatives. |
| C6 Organic findability | partially-satisfied | SEO metadata, JSON-LD, sitemap and robots exist; root/ES 404 duplicate title remains. |
| C7 Multi-language parity | satisfied | ES/EN pages, hreflang, html lang and slug-preserving switcher implemented. |
| C8 Accessibility | satisfied | Lighthouse accessibility passes and interactive controls are keyboard reachable. |
| C9 Performance | satisfied | Home and menu Lighthouse metrics pass thresholds. |
| C10 Privacy and consent | satisfied | No third-party widgets load before consent; banner, persistence and privacy page exist. |
| C11 Story / brand expression | satisfied | Story page renders content from `story.yaml` with brand-consistent treatment. |
| C12 Gallery | partially-satisfied | Required hero/story images exist from Pixabay; menu category images and responsive variants were skipped. |
| C13 404 and error states | satisfied | Branded 404 pages exist with home/menu/reservation links. |

## Notes

`site_url` is `https://mos.example`, a placeholder declared by the instance. Replace it before production. `npm install` reported 3 dependency vulnerabilities from the current package graph; no `npm audit fix --force` was applied because it could change the fixed stack unexpectedly.
