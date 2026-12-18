# Identity Governance Hygiene — Catalog Preparation

The Snow Packs catalog update is intentionally pending. The pack has no verified public GitHub repository or Pages URL yet, and `.github/CODEOWNERS` still contains placeholders. Do not add placeholder URLs or identities to `snow-packs/packs.json`.

Suggested metadata after publication:

- ID: `identity-governance-hygiene`
- Title: `Identity Governance Hygiene`
- Industry: `Financial Services`
- Function: `Compliance`
- Outcome: `prove-compliance`
- Setup: `local`
- Features: `Next.js`, `Cortex Agents`, `Cortex Analyst`, `Semantic Views`, `Synthetic Data`, `Governed Decision Log`

Publication sequence:

1. Replace the placeholder repository/Pages links in `docs/index.html`.
2. Replace the two CODEOWNERS handles with confirmed Snowflake employees.
3. Add 2-8 reviewed `assets/packs/identity-governance-hygiene-*.jpg` images to the catalog repository.
4. Add one `identity-governance-hygiene` entry to `packs.json` with only verified features and stable URLs.
5. Add the matching catalog row to `snow-packs/README.md`.
6. Run the catalog JSON, JavaScript, browser, link, and design checks.
