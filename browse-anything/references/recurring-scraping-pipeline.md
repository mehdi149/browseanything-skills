# Recurring Scraping Pipeline Pattern

A proven architecture for turning `browse-anything` into a daily automated
research agent. Used for real-estate hunting, price monitoring, job boards,
and any domain where fresh web data must be collected, deduplicated,
enriched, and scored.

## Architecture

```
Cron (daily)
  → Scrape (browse-anything x N sites)
    → Normalize (unify schemas)
      → Deduplicate (stable hash per listing)
        → Diff (new / updated / stale vs yesterday)
          → Enrich (location, price/m², image quality)
            → Score (weighted composite)
              → Select top-K + generate reasoning
                → Render dashboard (Flask + Jinja2)
```

## Key design decisions

1. **One prompt per site.** Each portal has distinct UI and anti-bot
   behaviour. Tailor the browse-anything prompt to the site rather than
   trying a generic prompt.
2. **Stable ID via content hash.** Use price + surface + city + rooms +
   description snippet. Merge multi-site hits into one record with a
   `sources` array.
3. **Diff before enrichment.** Only pay for enrichment (web searches,
   image downloads, ville-ideale lookups) on `new` and `updated`
   listings.
4. **City-level enrichment caching.** Cache average price/m² and location
   sentiment per city for 7 days. Most listings share the same communes.
5. **Scoring weights are user-tunable.** Typical weights:
   - Price attractiveness: 30%
   - Location quality: 25%
   - Surface/room ratio: 15%
   - Photo quality: 15%
   - Description signals: 10%
   - Recency: 5%
6. **Dashboard as thin Flask app.** Reads JSON from `data/` directory,
   no database needed for < 10k listings. Add a "Run now" button that
   shells out to the scrape script.

## File layout

```
config/criteria.json          # user search parameters
prompts/{site}.txt            # one browse-anything prompt per site
scripts/scrape_all.sh         # cron entrypoint
scripts/normalize.py
scripts/deduplicate.py
scripts/diff.py
scripts/enrich_*.py
scripts/score.py
scripts/select_top3.py
app.py                        # Flask dashboard
templates/dashboard.html      # Jinja2 template
```

## Pitfalls observed in production

- **Timeout clamping.** Host environments often limit foreground waits
  to 600 s, below browse-anything’s 900 s default. Use background
  execution + polling (see main skill pitfalls).
- **CAPTCHA on LeBonCoin.** Rotate `--proxy eu` and keep `--max-steps`
  conservative (60–80). If a site consistently fails, degrade
  gracefully: log the failure and continue with the other sites.
- **requires_input mid-scrape.** The agent may ask "Do you want me to
  sort by price?" and embed the raw results in the question. Inspect
  the message before submitting input — the task may already be done.
- **Photo URLs expire.** Download images immediately after scraping;
  don’t hot-link them in the dashboard.

## Example: real-estate criteria config

```json
{
  "region": "Île-de-France",
  "max_train_minutes_to_paris": 60,
  "property_type": "maison",
  "budget_max": 450000,
  "surface_min": 60,
  "rooms_min": 3,
  "cities": [
    "Versailles", "Saint-Germain-en-Laye", "Melun",
    "Mantes-la-Jolie", "Pontoise", "Massy", "Paliseau"
  ]
}
```
