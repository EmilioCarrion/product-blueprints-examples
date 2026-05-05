# DNA gaps

Generated: 2026-05-05T12:45:00+02:00  
Agent: Codex  
Model: GPT-5

## 1. Exact page inventory

**Location:** `species/capabilities.md` and `stack/conventions.md`

**What I decided:** Generated home, menu, reservation, contact, story, privacy, credits and 404 in ES/EN.

**Why:** The capabilities imply these routes, but only some are explicitly mandatory. Credits is needed because Pixabay images are used.

**Suggestion:** Add a canonical route inventory table with page key, required status, ES slug, EN slug and required structured data.

## 2. Root 404 duplicate title

**Location:** `species/quality.md` → SEO floor

**What I decided:** Kept a root `/404.html` plus localized `/es/404` and `/en/404`; the root and ES 404 share the same title.

**Why:** Astro convention expects a root 404, while species also asks for localized 404 pages. The DNA does not state whether the root 404 counts as a public locale page for unique-title checks.

**Suggestion:** Define whether root utility pages are included in per-locale SEO uniqueness rules.

## 3. Font sourcing

**Location:** `stack/technical.md` → “Self-host fonts”

**What I decided:** Used privacy-safe system font stacks approximating the requested serif/sans feel instead of downloading font packages.

**Why:** The DNA recommends self-hosted fonts but does not name exact font files or package versions. System fonts avoid third-party requests and layout shift.

**Suggestion:** Specify exact approved font packages, weights and preload requirements.

## 4. Content collection loading

**Location:** `stack/technical.md` → Content collections

**What I decided:** Copied instance YAML into `src/content/*` and validated through Astro content collections.

**Why:** The stack allows “build-time copy or content loader”, but does not require a specific loader implementation.

**Suggestion:** Provide a required script or loader pattern for copying instance content into Astro collections.

## 5. Pixabay selection quality

**Location:** `species/integrations/stock-photos.md`

**What I decided:** Accepted the highest coherent Pixabay results from brand-derived queries, even where images are atmospheric rather than exact depictions of Mòs dishes.

**Why:** Mòs is fictional and Pixabay results are imperfect; using real stock images still beats gray boxes and remains auditable via the manifest.

**Suggestion:** Add minimum visual acceptance examples or disallow certain subjects such as coffee/tea if food specificity matters.

## 6. Menu category imagery

**Location:** `species/capabilities.md` C12 and `species/integrations/stock-photos.md`

**What I decided:** Generated hero and story images, but skipped one representative image per menu category.

**Why:** The stock-photo contract says category images are optional in v1. Adding many images would increase page weight and stock-photo inconsistency.

**Suggestion:** Clarify whether category imagery is optional or required for C12 scoring.

## 7. CoverManager embed URL

**Location:** `species/integrations/reservations.md`

**What I decided:** Used an iframe URL pattern based on the placeholder restaurant id `mos-demo` and locale path.

**Why:** The DNA says “official embed snippet” but does not include the exact snippet shape.

**Suggestion:** Store provider-specific embed URL templates in `instance/config/integrations.yaml`.

## 8. Tally locale support

**Location:** `species/integrations/forms.md`

**What I decided:** Used one placeholder form id with a `lang` URL parameter for ES/EN.

**Why:** The instance provides a single string form id, not per-locale ids.

**Suggestion:** Require either confirmed Tally locale parameters or per-locale form ids.

## 9. Consent granularity model

**Location:** `stack/components.md` → ConsentBanner

**What I decided:** Stored granular booleans for reservations, forms, maps and analytics, with “accept all” granting the three active processors and analytics remaining false.

**Why:** Analytics is disabled in the instance, so granting it would be misleading.

**Suggestion:** Define exact consent-state semantics when an integration category is disabled.

## 10. Map loading trigger

**Location:** `species/integrations/maps.md`

**What I decided:** The map loads after both consent and viewport intersection on the contact page.

**Why:** This matches the performance guidance while preserving the consent gate.

**Suggestion:** Add a testable state machine for map loading: pre-consent, consented-not-visible, visible-loading, loaded, failed.

## 11. Privacy page legal depth

**Location:** `species/capabilities.md` C10

**What I decided:** Wrote a concise RGPD/LSSI basics page rather than a lawyer-grade policy.

**Why:** The species requires basics but does not provide legal copy, business entity data, retention periods, or processor legal links.

**Suggestion:** Add a privacy-policy content contract with required fields and processor URLs.

## 12. Judge evaluation method

**Location:** `species/eval/judge-prompts.md`

**What I decided:** Performed a self-judge textual evaluation without screenshots from a separate vision model.

**Why:** The protocol permits the agent itself “if confident”, and no screenshot harness is specified.

**Suggestion:** Add an executable screenshot capture and judge invocation script, or mark judge scores as self-evaluation when no external judge is available.

## 13. i18n parity validation depth

**Location:** `stack/conventions.md` → Testing surface

**What I decided:** Implemented a smoke check for locale markers and relied on Zod schemas for required content fields.

**Why:** A full recursive YAML i18n parity validator was not specified and would require defining optional-vs-required paths beyond the current schema.

**Suggestion:** Provide a reference parity validator that understands the schema metadata.

## 14. Image responsive variants

**Location:** `species/integrations/stock-photos.md`

**What I decided:** Generated one WebP per slot at the target display size, with width/height attributes, but did not create all responsive width variants.

**Why:** The build is small enough to pass Lighthouse budgets, and the minimum deliverable does not specify exact naming for variants.

**Suggestion:** Define required derivative filenames and `srcset` generation rules.

## 15. No backend failure simulation

**Location:** `species/integrations/reservations.md` and `forms.md`

**What I decided:** Added fallback channels and lazy iframes but did not programmatically simulate third-party timeout or “form not found”.

**Why:** The integrations use placeholder ids and external providers; deterministic failure simulation is not specified.

**Suggestion:** Add Playwright tests with network blocking for CoverManager, Tally and Carto.

## 16. Site URL placeholder

**Location:** `instance/config/site.yaml`

**What I decided:** Used `https://mos.example` consistently in canonical, OG, JSON-LD, robots and sitemap.

**Why:** The instance explicitly declares this placeholder domain and instructs the agent to use it consistently.

**Suggestion:** Add a deployment readiness flag that fails production builds when `site_url` ends in `.example`.
