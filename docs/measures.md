# Flagging Logic — Hospice Early-Warning Dashboard (Demo)

> **Synthetic demo data — not real NHS figures.** All hospices, figures
> and thresholds in this document are invented for demonstration.

## Why this exists

Hospice data returns need to give executive leadership early warning when
a hospice is at risk of financial failure or closure — early enough to
offer support, not after the event. This demo shows how routine returns
can be turned into a simple, explainable risk flag.

## Inputs (per hospice, per return)

| Field | What it means |
|---|---|
| `monthly_income_gbp` | Total monthly income in the return |
| `monthly_costs_gbp` | Total monthly costs in the return |
| `monthly_surplus_deficit_gbp` | Income minus costs (negative = deficit) |
| `reserves_months` | How many months the hospice could keep running on reserves alone |
| `staff_vacancy_pct` | Share of posts vacant |
| `occupancy_pct` | Share of beds occupied |

## Risk score

Points are added for each warning sign. The score is deliberately simple
so anyone reading the dashboard can see *why* a hospice is flagged.

| Warning sign | Points |
|---|---|
| Reserves under 2 months | +40 |
| Reserves 2 to under 4 months | +20 |
| Costs higher than income (deficit) | +25 |
| Costs above 97% of income | +10 |
| Staff vacancy 18% or higher | +15 |
| Staff vacancy 12–17% | +5 |
| Occupancy under 70% | +10 |

## Risk flags

| Flag | Score | Meaning | Action in the demo |
|---|---|---|---|
| 🟢 Green | 0–34 | No warning signs needing action | Routine monitoring |
| 🟡 Amber | 35–54 | One or more warning signs | Check in with the hospice; review next return |
| 🔴 Red | 55+ | Multiple serious warning signs | Urgent conversation and support planning |

## Demo results (synthetic data, 24 fictional hospices)

| Flag | Hospices |
|---|---|
| 🟢 Green | 19 |
| 🟡 Amber | 4 — Hospice E, Hospice J, Hospice K, Hospice P |
| 🔴 Red | 1 — Hospice T |

Reserves in the demo range from 1.6 to 11.0 months (median 5.9 months).
The single Red flag in the demo, Hospice T (score 60), is driven by
reserves of 3.5 months (+20), a monthly deficit (+25) and 18% staff
vacancies (+15) — the full breakdown is in the dashboard file.

## What this is not

- It is not a clinical safety assessment.
- It does not predict closure. A Red flag means "talk to this hospice
  soon", not "this hospice will close".
- Thresholds here are illustrative. In a real service they would be
  agreed with finance, quality and clinical colleagues.
