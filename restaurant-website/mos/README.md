# Mòs — restaurant-website regeneration

A fictional Mediterranean bistro in Ruzafa, Valencia. The first end-to-end regeneration from the `restaurant-website` blueprint.

## What this is

- **`dist/`** — the deployed static site, built by Astro from the agent's generated source.
- **`reports/regeneration-report.md`** — what the agent did, capability-by-capability status, Lighthouse scores.
- **`reports/dna-gaps.md`** — every place where the blueprint was ambiguous and the agent had to use judgment. The most informative artifact for blueprint authors.
- **`reports/brand.tokens.yaml`** — visual tokens (palette, typography) the agent derived from the prose `brand.md`.

## Run details

- **Blueprint:** [restaurant-website](https://github.com/EmilioCarrion/product-blueprints/tree/main/blueprints/restaurant-website) v0.1
- **Run:** #2 (the second regeneration of the same instance, after gaps from Run #1 informed species improvements)
- **Agent:** Codex CLI
- **Model:** GPT-5
- **Locales:** Spanish (default), English

## Caveats

- This is a **fictional restaurant**. The address, menu, and stories are invented. The reservation and form integrations point to placeholder IDs and won't function.
- The site was generated with `site_url` pointing to a local domain. Canonical URLs and the OG card reference that domain. For an accurate hosted version, the site needs a regeneration with `site_url: https://emiliocarrion.github.io/product-blueprints-examples/restaurant-website/mos/dist`.
