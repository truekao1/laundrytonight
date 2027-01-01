# Adding a city page (LaundryTonight)

1. Pick a city not yet in `data/cities/`. Candidates: Chicago, San Francisco, Boston, Washington DC, Philadelphia, Seattle.
2. Find providers on their own public pages. Record the services, published hours and any cutoff, notice requirement or price exactly as published.
3. Never invent a business, address, phone, hours or price. Omit fields the source doesn't publish, and use `locationNote` for mobile or service-area businesses without a published street address. Prefer visible page text when it conflicts with hidden metadata; if the page contradicts itself on an important detail, leave that listing out.
4. Add one or more https sources and a `lastChecked` date to every listing.
5. Create `data/cities/<st>-<city-slug>.json` from `scripts/city.template.json`. Run `npm run check`. Commit as `LaundryTonight <editor@laundrytonight.example>`, push `main`, run `npm run indexnow`.
