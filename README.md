# slab-factory-assets

Pokémon graded-slab assets for the slab-factory pipeline.
**Visual reference only — not shipped product assets.**

Everything is committed directly into the repo — just clone or download-zip to get it all:

```
git clone https://github.com/bweezy615/slab-factory-assets.git
```

## Contents

| Folder | What | Count |
|--------|------|-------|
| `templates/` | Logo-free base slab frames (PSA, CGC, BGS gold/silver, TAG) | 6 PNGs |
| `sample/` | Example composites (incl. a finished Charizard PSA-10) | 3 files |
| `scraped/courtyard/PSA/` | PSA slab scans (front + back) | 1,067 certs |
| `scraped/courtyard/CGC/` | CGC slab scans (front + back) | 1,545 certs |
| `scraped/courtyard/BGS/` | BGS slab scans (front + back) | 1,405 certs |
| `scraped/packz/PSA/` | PSA slab scans (front only) | 21 |

Scan naming: `<GRADER>-<cert>-front.jpg` / `-back.jpg`. Courtyard has fronts + backs; Packz fronts only.

> Note: the `scraped/` set is the Pokémon-only subset that was on disk. The full "every cert past
> Algolia's 5,000-per-query cap" haul was **not** run — say so if you need the complete pull.
