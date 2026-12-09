# US Solar Lease Escalator & Buyout Reference Data (2026)

Open-source JSON reference dataset covering typical US residential solar lease / PPA annual escalator clauses (0%–3.9%), 25-year cumulative payment multipliers, and state-level electricity rate benchmarks used to evaluate solar lease buyouts vs. home-sale transfers.

Interactive audit calculator & full state-by-state breakdown:
- **[SolarLeaseAudit.com](https://solarleaseaudit.com/)** — Free 25-year solar lease & PPA escalator audit calculator
- **[Provider Buyout & Escalator Benchmarks](https://solarleaseaudit.com/providers/)** — Sunrun, Sunnova, Freedom Forever & PPA contract comparisons

## Key Escalator Formula

Given Year-1 monthly payment $P_1$ and annual escalator rate $r$ (commonly `2.9%` or `3.5%`):

$$\text{Year } t \text{ Monthly Payment} = P_1 \cdot (1 + r)^{t-1}$$

$$\text{25-Year Cumulative Lease Total} = \sum_{t=1}^{25} 12 \cdot P_1 \cdot (1 + r)^{t-1}$$

At a `2.9%` annual escalator, Year-25 monthly payments are **1.99×** Year-1 payments (nearly double).

## Files

- `escalator-multipliers.json` — Pre-computed 20-year and 25-year cumulative multipliers for 0.0% to 3.9% annual escalators.
- `LICENSE` — MIT License.
