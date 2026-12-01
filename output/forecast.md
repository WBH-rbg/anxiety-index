# Outlook from the week ending 2026-11-28

Current reading: **26 (Moderate)**. The table shows where a small statistical model expects the headline to be, with ranges taken from the model's own historical errors. Treat it as tendency, not prediction: at these horizons the model beats "no change" only modestly (see the track record below), and scheduled catalysts in `lookahead.md` can override any of it.

| Weeks ahead | Week ending | Expected | 50% range | 80% range | Chance up 5+ | Chance down 5+ | Chance High or Severe | Chance below 50 |
|---|---|---|---|---|---|---|---|---|
| 1 | 2026-12-05 | 28 (Moderate) | 24–31 | 19–38 | 24% | 16% | 0% | 97% |
| 2 | 2026-12-12 | 30 (Moderate) | 24–36 | 16–45 | 43% | 20% | 1% | 94% |
| 4 | 2026-12-26 | 33 (Moderate) | 23–42 | 12–55 | 54% | 22% | 1% | 86% |
| 8 | 2027-01-23 | 36 (Moderate) | 22–51 | 7–64 | 61% | 24% | 3% | 72% |

## Why (four-week horizon)

Expected change in points, by what is driving it:

- Where the reading sits relative to normal, and its recent momentum: **+3.8**
- How much of it is shock-driven (safety, geopolitics, disasters), which fades faster: **+1.8**
- How much of it is background pressure (cost of living, jobs, politics), which persists: **+0.7**

Largest single factors: public safety and unrest reading (+2.6); the hottest dimension (+2.0); the headline level (+1.5); distance from the 13-week average (-0.7).

## What has usually happened from here

Weeks since 2010 that showed the same band, and where the headline was afterwards:

| Band now | Weeks ahead | Weeks | Average then | Average later | Higher by 5+ | Lower by 5+ | High or Severe later | Below 50 later |
|---|---|---|---|---|---|---|---|---|
| Low | 2 | 142 | 9.9 | 17.1 | 36% | 13% | 1% | 93% |
| **Moderate** | 2 | 258 | 35.8 | 37.3 | 38% | 36% | 0% | 78% |
| Elevated | 2 | 297 | 64.6 | 60.8 | 23% | 43% | 8% | 23% |
| High | 2 | 146 | 87.6 | 85.8 | 11% | 29% | 82% | 0% |
| Severe | 2 | 38 | 97.7 | 96.0 | 0% | 11% | 100% | 0% |
| Low | 4 | 142 | 9.9 | 21.7 | 51% | 11% | 0% | 88% |
| **Moderate** | 4 | 258 | 35.8 | 39.3 | 45% | 36% | 2% | 68% |
| Elevated | 4 | 295 | 64.6 | 58.4 | 26% | 49% | 14% | 33% |
| High | 4 | 146 | 87.6 | 83.3 | 16% | 43% | 69% | 1% |
| Severe | 4 | 38 | 97.7 | 93.5 | 0% | 29% | 95% | 0% |
| Low | 8 | 142 | 9.9 | 31.1 | 67% | 11% | 0% | 75% |
| **Moderate** | 8 | 258 | 35.8 | 41.0 | 54% | 35% | 4% | 59% |
| Elevated | 8 | 291 | 64.6 | 55.7 | 31% | 54% | 20% | 43% |
| High | 8 | 146 | 87.6 | 76.9 | 21% | 54% | 55% | 12% |
| Severe | 8 | 38 | 97.7 | 91.2 | 0% | 53% | 92% | 0% |

## Track record (yearly-refit backtest, no look-ahead)

Mean absolute error in percentile points, 2010 onward. "Persistence" is the forecast that nothing changes.

| Weeks ahead | Weeks tested | Persistence error | Model error | Improvement | Direction right | Direction right when confident | Weeks that rose 5+ | Weeks that fell 5+ |
|---|---|---|---|---|---|---|---|---|
| 1.0 | 882.0 | 6.22 | 6.15 | +1% | 58% | 67% | 19% | 24% |
| 2.0 | 881.0 | 9.46 | 9.25 | +2% | 60% | 71% | 26% | 32% |
| 4.0 | 879.0 | 13.53 | 12.94 | +4% | 65% | 76% | 33% | 37% |
| 8.0 | 875.0 | 19.51 | 17.75 | +9% | 68% | 76% | 40% | 41% |

How to read this: the index is persistent, so the best one- or two-week forecast is close to the current reading. The model's edge grows with the horizon because it knows two things persistence doesn't: readings far above normal ease back, and anxiety driven by shocks fades faster than anxiety driven by background pressure. "Confident" means the quarter of weeks where the model expected the largest moves.

The model is half-weight ridge regression on the current level, recent momentum, and the six dimension readings with their four-week changes; it is refit every year on data up to that year. Forecasts are stored in `ai_index.forecasts` so they can be scored against what actually happened.

## Forecasts issued so far, scored

| Weeks ahead | Forecasts scored | Model error | Persistence error | Inside 80% range |
|---|---|---|---|---|
| 1 | 5 | 9.1 | 7.6 | 60% |
| 2 | 4 | 15.1 | 14.6 | 50% |
| 4 | 2 | 24.6 | 29.2 | 50% |

Most recent scored forecasts:

| Issued for week | Weeks ahead | Target week | Forecast | Actual | Error |
|---|---|---|---|---|---|
| 2026-10-24 | 1 | 2026-10-31 | 58 | 61 | -2.7 |
| 2026-10-24 | 2 | 2026-11-07 | 58 | 58 | -0.5 |
| 2026-10-24 | 4 | 2026-11-21 | 57 | 41 | +16.3 |
| 2026-10-31 | 1 | 2026-11-07 | 60 | 58 | +2.1 |
| 2026-10-31 | 2 | 2026-11-14 | 60 | 52 | +8.2 |
| 2026-10-31 | 4 | 2026-11-28 | 59 | 26 | +32.9 |
| 2026-11-07 | 1 | 2026-11-14 | 62 | 52 | +9.4 |
| 2026-11-07 | 2 | 2026-11-21 | 62 | 41 | +21.3 |
| 2026-11-14 | 1 | 2026-11-21 | 56 | 41 | +15.4 |
| 2026-11-14 | 2 | 2026-11-28 | 57 | 26 | +30.3 |
| 2026-11-21 | 1 | 2026-11-28 | 42 | 26 | +15.7 |
