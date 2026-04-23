# Marutee CFD — BD Hunt Dashboard

Interactive HTML dashboard for Marutee's CFD business-development target list across USA (Michigan + Rest-of-USA, Tier 1/2 + Mid-Size) and Singapore (Core + Upper bands).

**Live site:** https://<your-username>.github.io/<repo-name>/

## What's inside

- **144 targets** across two regions (115 USA + 29 Singapore)
- **6 KPI cards** (Total / USA / Michigan / Singapore / High-Ease / ITAR-High)
- **6 interactive charts** (Segment, Industry, Pillar, Ease, ITAR, Region x Segment)
- **Sortable, filterable master table** with every company, contact title, outreach angle
- **Filters:** Region, Segment, Industry, Ease, ITAR, free-text search
- **Reference panels:** Outreach angles by pillar, target roles by category

## Tech

Single self-contained `index.html` - no build, no server. Chart.js is the only external dependency (loaded via CDN from jsdelivr).

## Data currency

Data embedded in the page was extracted from `Marutee_CFD_USA_Targets_v2.xlsx` and `Marutee_CFD_Singapore_Targets_v2.xlsx`. To refresh, rebuild those workbooks and re-export JSON, then replace the `const BUNDLE = {...}` block inside `index.html`.

## License

Internal Marutee use. Do not redistribute target company list without permission.
