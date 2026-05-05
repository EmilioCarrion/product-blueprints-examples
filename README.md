# Product Blueprints — Examples Gallery

Real regenerations from the [`product-blueprints`](https://github.com/EmilioCarrion/product-blueprints) library, hosted on GitHub Pages.

Each example is a real product instantiated by an agentic LLM from a blueprint in the library. The folder structure is `<blueprint>/<instance>/` where `dist/` is the deployed static site and `reports/` contains what the agent did and what it found ambiguous.

## Live examples

- **[Mòs](https://emiliocarrion.github.io/product-blueprints-examples/restaurant-website/mos/dist/)** — a fictional Mediterranean bistro in Valencia. Generated from the [`restaurant-website`](https://github.com/EmilioCarrion/product-blueprints/tree/main/blueprints/restaurant-website) blueprint. Run #2, Codex CLI with GPT-5.

## Why a separate repo

The library repo holds the DNA. This repo holds the evidence. Keeping them separate means the library stays small and conceptual; the gallery can grow with as many regenerations as people want to contribute.

## Contributing a regeneration

Fork [`product-blueprints`](https://github.com/EmilioCarrion/product-blueprints), instance a blueprint, run an agent end-to-end, and open a PR here adding your folder under `<blueprint>/<your-instance>/`. Include the built `dist/` and the agent's reports.

See the contributing guide in the library repo for details.

## License

MIT.
