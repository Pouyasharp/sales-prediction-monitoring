# Sales Prediction — Monitoring & Forecasting Tool

> **An anonymized portfolio writeup of a per-venue sales monitoring + forecasting
> tool. Workbook shows the M1/M2/M3 measurement cycle, the column schema, and
> the action framework — with all client-identifying information redacted.**

---

## TL;DR

This is a **tactical sales monitoring + forecasting tool** designed to be used
in a multi-venue live-entertainment context. For each venue it captures:

1. **A 3-measurement cycle** — M1 (pre-launch forecast), M2 (post-launch
   early signal), M3 (continued monitoring)
2. **For each measurement** — predicted tickets & ROAS, plus actuals
3. **Operational context** — show frequency, ideal days, worst day, capacity,
   occupancy forecast
4. **Concrete actions** — bucketed by what to do this week vs. monitor for
5. **Time stamps** — date of analysis, 1st monitoring, 2nd monitoring

The 3-sheet workbook ships a fully **anonymized copy** with the schema, the
methodology, and the action framework intact.

This tool is the **operational companion** to the Marketing Mixed Model
(see [mmm-marketing-mixed-modeling](https://github.com/Pouyasharp/mmm-marketing-mixed-modeling)):
the MMM produces the model coefficients; this tool produces the
per-venue decision artifact that the renewals / media-buying / systems
teams actually act on.

---

## The 3-measurement cycle

The key insight of this tool is that **forecasts are not a one-shot
deliverable** — they're a cycle:

```
 ┌──────────┐      ┌──────────────┐      ┌──────────────┐
 │  M1      │      │   M2         │      │   M3         │
 │  Pre-data│ ───► │  Post-data   │ ───► │  Continued   │
 │  forecast│      │  monitoring  │      │  monitoring  │
 └──────────┘      └──────────────┘      └──────────────┘
      │                   │                     │
      ▼                   ▼                     ▼
  Predicted Tix/ROAS  Predicted + Real      Predicted + Real
  (set expectations)  (validate forecast,   (refine forecast,
                        trigger actions)     trigger final
                                              course-corrections)
```

For each measurement, the tool records:
- **Predicted** ticket count and ROAS (with confidence band)
- **Real** ticket count and ROAS (when available)
- **Action** items — concrete, time-bounded, with thresholds

---

## Workbook structure (3 sheets, fully anonymized)

### `All Cities` — the master view

| # | Column | What it captures |
|---|--------|------------------|
| 1 | Venue | City name (anonymized to `City_01`..`City_14`) |
| 2 | M1 (Tix/ROAS) | Pre-launch forecast (Tix count + ROAS %) |
| 3 | M1 Real | Actual Tix / ROAS (when available) |
| 4 | M2 (Tix/ROAS) | Post-launch forecast |
| 5 | M2 Real | Actual |
| 6 | M3 (Tix/ROAS) | Continued-monitoring forecast |
| 7 | M3 Real | Actual |
| 8 | Show Frequency | `1/W \| 3/Night \| 12/M` (per week, per night, per month) |
| 9 | Ideal Days | Top 3 days of the week |
| 10 | Worst Day | Bottom 3 days (often used to recommend "don't run on these days") |
| 11 | Capacity | Maximum monthly ticket capacity |
| 12 | OR Forecast | Occupancy rate forecast range |
| 13 | Action | Concrete, time-bounded next steps with thresholds |
| 14 | Date of Analysis | When the M1 forecast was issued |
| 15 | 1st Monitoring (Post-data) | When M2 is expected to be measured |
| 16 | 2nd Monitoring (M2 data) | When M3 is expected to be measured |

**14 venues** tracked, across **6 analysis cohorts** (`[date-M1-cohort-A]`
through `[date-M1-cohort-F]`).

### `Tampa` — a per-venue detail view (template)

A single-venue view of the same schema. This is the working template a
team member uses when they need to deep-dive on one venue.

### `Simulations ` — placeholder for forward-looking scenario runs

(Empty in the current snapshot — kept as a structural placeholder for
future Monte Carlo or what-if runs.)

---

## The action framework — what makes this useful

The `Action` column is the **operational heart** of the tool. Every
venue has 1–4 concrete, threshold-triggered actions. They fall into
roughly five families:

| Family | Example | When to use |
|--------|---------|-------------|
| **Capacity** | "Limit to 1 day/month (2 shows)" | When occupancy is too low to justify more shows |
| **Overflow** | "Open a Saturday overflow once any Friday hits ≥ 70% capacity" | When demand is squeezing the regular schedule |
| **Concentration** | "Reduce show frequency to concentrate demand and maintain higher occupancy" | When supply is out-pacing demand |
| **Channel mix** | "Tight-target ads only: retargeting + exact-match search; pause if ROAS < 80%" | When paid efficiency is below threshold |
| **Local outreach** | "List on all local event calendars, local municipal bulletin, community groups, schools/colleges, tourism office" | When paid reach is exhausted, organic/community is the lever |
| **Weather/season** | "Trigger a 48-hour weather pass offer when forecasted rain probability > 60%" | When external conditions threaten attendance |

Each action is **time-bounded** ("10–14 days before each event day") and
**threshold-triggered** ("if pre-sales < 20 tickets by T-7, deploy…"),
not a generic suggestion.

---

## What was sanitized (and what wasn't)

This is a **public portfolio copy**. Client-identifying information has
been stripped:

| Sanitized | Replaced with |
|-----------|---------------|
| 14 real venue names (Tampa, Catonsville, Karlshamn, …) | `City_01`..`City_14` (consistent mapping) |
| Specific ticket counts ("222 Tix", "1,054 Tix") | `X.XX tix` placeholders |
| Specific ROAS % ("ROAS ≈ 377%", "ROAS ~ 105%") | `ROAS ≈ XX%` placeholders |
| Specific dates ("13.06.2025", "21.10.2025") | `[date-M1-cohort-A]`..`[date-M1-cohort-F]` tokens |
| Berlin (Pink Floyd) — show title | `City_12` (city anonymized, show name dropped) |
| Saint Ours FR — region tag | `City_11` (region tag dropped) |
| Vancouver-specific place names (Waterfront, Metrotown, Richmond/Brighouse) | "regional transit hubs" / "suburban regions A, B, C" |
| WeChat / Punjabi community group references | "messaging-app community groups" (kept multilingual intent) |
| Rain Pass — branded offer name | "weather pass" |
| Specific ticket thresholds ("20 tickets by T-7", "20-30 orders") | `X.XX tickets` / `X.XX–X.XX orders` |

What was **kept intact**:

- All 16 columns of the schema
- The 3-measurement cycle structure (M1 / M2 / M3, predicted + real)
- Show frequency patterns ("1/W | 3/Night | 12/M", "1/W | 2/Night | 8/M")
- Day-of-week rankings (Ideal Days, Worst Day)
- The 5 action families (capacity, overflow, concentration, channel, outreach, weather)
- The 6 analysis-date cohort structure
- Qualitative thresholds (e.g. "raise price only when average OR is +70%")

This means the workbook **demonstrates the operational framework**
without revealing the client's specific venues, ticket numbers, or
performance numbers.

---

## How this relates to the MMM

The MMM produces **per-city statistical model output** (NCA / PCA /
SARIMA / HBM / latent-class — see
[mmm-marketing-mixed-modeling](https://github.com/Pouyasharp/mmm-marketing-mixed-modeling)).

This tool produces the **per-venue decision artifact** that the team
acts on. The two are complementary:

| | MMM | Sales Prediction |
|---|-----|------------------|
| **Cadence** | Quarterly / annual review | Weekly / per-launch |
| **Output** | Model coefficients + per-city recommendations | Per-venue forecast + actions |
| **Audience** | Analytics + renewals | Renewals + media buying + ticketing |
| **Method** | NCA, PCA, SARIMA, HBM, latent-class, diff-in-diff | Time-stamped monitoring + threshold-triggered actions |
| **Question answered** | "Why is city X underperforming?" | "What should we do this week for venue Y?" |

---

## How to open this

The file is a standard `.xlsx`. Open in:

- **Microsoft Excel** (Windows / Mac)
- **LibreOffice Calc** (Linux / free)
- **Google Sheets** (File → Import)
- **Apple Numbers** (Mac)

---

## What this demonstrates (for a portfolio reviewer)

If you're hiring for marketing analytics, growth analytics, or
operational analytics, this tool shows:

1. **Schema design** — 16 columns designed to capture both the
   forecast (what we think will happen) and the actual (what
   happened), and the action (what we'll do about it).
2. **Measurement cycle thinking** — forecasts are not one-shot;
   the M1/M2/M3 cycle bakes in iteration and learning.
3. **Threshold-triggered recommendations** — every action has a
   measurable threshold ("if pre-sales < 20 tickets by T-7"),
   not a vague suggestion.
4. **Operational orientation** — this is a tool built for the
   renewals and media-buying teams, not just an analytics
   deliverable.
5. **Defensible anonymization** — the schema and decision logic
   are fully visible; only venue names and operational
   thresholds are stripped.

---

## What I'd do differently if I were rebuilding this in 2026

- **Add a Monte Carlo layer to the M2/M3 forecasts.** Right now
  the predictions are point estimates with implicit uncertainty.
  Adding a 5,000-run simulation per venue with the empirical
  residuals from M1 would let me put a 90% CI on each prediction
  — useful for "is this underperforming or just unlucky?"
- **Add a "Confidence" column to each prediction.** Right now the
  Action column carries the threshold logic, but a separate
  confidence score would let the team prioritize review effort.
- **Move from spreadsheet to a small Streamlit / ObservableHQ
  dashboard.** The current workbook is great for a single
  analyst but doesn't scale to multiple team members
  collaborating. A dashboard with a write-back to the spreadsheet
  would close that loop.

---

## License & attribution

The methodology and workbook structure in this repository are
MIT-licensed and authored by **Pouya Zargar** in 2025.

The original tool was built for a confidential client engagement;
all client-identifying data has been removed. The methodology,
schema, and action framework are the author's own work and are
released publicly for portfolio purposes.

```
MIT License — Copyright (c) 2025 Pouya Zargar
```

---

## File listing

| File | Description |
|------|-------------|
| `Sales_Prediction_anonymized.xlsx` | The 3-sheet workbook (sanitized) |
| `README.md` | This file |
| `LICENSE` | MIT license |
| `.gitignore` | Standard Python + OS exclusions |
