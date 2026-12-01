# Hospice Early-Warning Dashboard — Mock-up (Demo)

> **Synthetic demo data — not real NHS figures.** All hospices and
> figures are invented. Hospice names are fictional (Hospice A–X).

## At a glance (24 fictional hospices)

| Flag | Count | Share |
|---|---|---|
| 🟢 Green | 19 | 79% |
| 🟡 Amber | 4 | 17% |
| 🔴 Red | 1 | 4% |

![Risk scores for the 24 fictional hospices](risk_scores.png)

## Needs attention now

| Hospice | Flag | Risk score | Reserves | Monthly position | Vacancy |
|---|---|---|---|---|---|
| Hospice T | 🔴 Red | 60 | 3.5 months | deficit (−£8,169) | 18% |
| Hospice E | 🟡 Amber | 45 | 2.7 months | deficit (−£27,689) | 7% |
| Hospice J | 🟡 Amber | 40 | 1.7 months | surplus | 8% |
| Hospice K | 🟡 Amber | 40 | 1.6 months | surplus | 2% |
| Hospice P | 🟡 Amber | 35 | 3.3 months | surplus | 18% |

See `data/hospice_returns_synthetic.csv` for the exact figures behind
each row, and `measures.md` for how the risk score is built.

## What a real dashboard page would show

1. **Headline tiles:** hospices reporting this month, Red / Amber / Green
   counts, and how those counts changed since the last return.
2. **Risk table:** one row per hospice, sorted by risk score, with the
   reason for the flag in plain words — not just a colour.
3. **Trend:** reserves and surplus/deficit over the last 6 returns, so a
   slow decline is visible before it becomes a crisis.
4. **Drill-down:** clicking a hospice shows its returns history and the
   score breakdown, so the conversation starts from evidence.

## Design principles

- **Plain language first.** A director should understand the flag without
  needing the methodology document.
- **Explainable, not a black box.** Every flag can be traced back to the
  handful of warning signs in `measures.md`.
- **Sensitive by default.** This is end-of-life care. The dashboard is
  for supporting hospices, and the language in it should reflect that —
  "needs support" rather than "failing".
