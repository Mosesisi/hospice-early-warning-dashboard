# Hospice Early-Warning Dashboard

A demo showing how routine hospice data returns can be turned into a
simple, explainable early-warning flag — so executive leadership can
offer support to a hospice *before* it is in crisis, not after.

> **Synthetic demo data — not real NHS figures.** Every hospice in this
> repo is fictional (Hospice A–X), every figure is invented, and the risk
> thresholds are illustrative. No real hospice is named and no real
> hospice figures are used.

## The real work behind this demo

In my NHS England role I worked on hospice data returns that gave
Executive leadership and Ministers early warning of hospices at risk of
financial failure or closure, alongside national Palliative and End of
Life Care transformation work. The skill is the same one this demo
shows: turning routine returns into a short, honest summary that a
leader can act on.

## What is in this repo

| File | What it is |
|---|---|
| `data/hospice_returns_synthetic.csv` | 24 fictional hospices: beds, monthly income/costs, reserves, staff vacancies, occupancy, risk score and flag |
| `docs/dashboard.md` | Dashboard mock-up: headline counts, the hospices needing attention, and what a real dashboard page would show |
| `docs/risk_scores.png` | Chart of risk scores across the 24 fictional hospices |
| `docs/measures.md` | How the risk score and flags are built, point by point |
| `docs/executive_summary_template.md` | A copy-and-use template for the monthly executive summary |

## How the flag works

Points are added for each warning sign — low reserves, a monthly
deficit, high staff vacancies, low occupancy. Full logic in
`docs/measures.md`.

| Flag | Score | Meaning |
|---|---|---|
| 🟢 Green | 0–34 | No warning signs needing action |
| 🟡 Amber | 35–54 | One or more warning signs — check in |
| 🔴 Red | 55+ | Multiple serious warning signs — urgent conversation |

## Demo results (synthetic data, 24 fictional hospices)

| Flag | Count |
|---|---|
| 🟢 Green | 19 |
| 🟡 Amber | 4 |
| 🔴 Red | 1 (Hospice T, score 60) |

Reserves range from 1.6 to 11.0 months (median 5.9 months).

## A note on tone

This is end-of-life care. The dashboard is for *supporting* hospices,
and its language should reflect that — "needs support", not "failing".
A Red flag means "talk to this hospice soon", not "this hospice will
close". It is a financial and operational flag, not a clinical safety
assessment.

## Skills demonstrated

- Data returns design and analysis (Excel, Power BI)
- Risk flagging and executive reporting
- Governance and Palliative and End of Life Care programme knowledge
- Writing for decision-makers: short, plain, evidenced

## Licence

MIT — see `LICENSE`.
