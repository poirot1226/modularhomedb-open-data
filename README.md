# ModularHomeDB Open Data (`modularhomedb-open-data`)

Open JSON datasets backing [ModularHomeDB](https://modularhomedb.com/) — an independent US modular home landed-cost and state regulatory reference database.

Licensed under **Creative Commons Attribution 4.0 International (`CC-BY-4.0`)**.

## Why this dataset exists

Most US modular home listings quote only the **factory box price** (`$78–$168+/sq ft` in core markets, higher in Title 24 California), omitting foundation engineering, crane setting, oversize haulage, municipal or rural well/septic utilities, and state wind/snow/seismic upgrades. Turnkey installed budgets typically run **35%–60%+ above** factory-only quotes (excluding raw land).

## Included Datasets (`data/`)

| File | Coverage | Verification Tier | Canonical Page |
|---|---|---|---|
| `data/states-50-summary.json` | All 50 US states | 6 `Verified (.gov)` + 44 `Census/BLS Model` | https://modularhomedb.com/ |
| `data/states-6-deep-verified.json` | TX, FL, MI, OH, NC, CA | Full statute refs, `.gov` registry URLs, foundation/crane/utility/hazard line items | https://modularhomedb.com/modular-home-cost-calculator/ |
| `data/manufacturers-30-verified.json` | 30 plants & regional builders | `verified_license_id` (TX TDLR `#IHM`/`#IHB`, CA CSLB/HCD) & `state_portal_referenced` | https://modularhomedb.com/manufacturers/ |

## Interactive Tools & State Guides

- **50-State Landed Cost Calculator**: https://modularhomedb.com/modular-home-cost-calculator/
- **Methodology & Data Tiers**: https://modularhomedb.com/methodology/
- **HUD vs. IRC Modular Code & Financing**: https://modularhomedb.com/manufactured-vs-modular-home/
- **Deep-Verified State Guides**:
  - Texas: https://modularhomedb.com/state/texas/
  - Florida: https://modularhomedb.com/state/florida/
  - Michigan: https://modularhomedb.com/state/michigan/
  - Ohio: https://modularhomedb.com/state/ohio/
  - North Carolina: https://modularhomedb.com/state/north-carolina/
  - California: https://modularhomedb.com/state/california/

## Attribution (`CC-BY-4.0`)

Please credit **ModularHomeDB** with a link to `https://modularhomedb.com` (or the relevant dataset page) when using these files in research, journalism, newsletters, or applications:

```text
Data source: ModularHomeDB (https://modularhomedb.com), licensed under CC-BY-4.0.
```

Data corrections from licensed plants, builders, or state agencies can be submitted to `contact@modularhomedb.com`.
