# Outlook from the week ending 2026-11-28

Current reading: **27 (Moderate)**. The table shows where a small statistical model expects the headline to be, with ranges taken from the model's own historical errors. Treat it as tendency, not prediction: at these horizons the model beats "no change" only modestly (see the track record below), and scheduled catalysts in `lookahead.md` can override any of it.

| Weeks ahead | Week ending | Expected | 50% range | 80% range | Chance up 5+ | Chance down 5+ | Chance High or Severe | Chance below 50 |
|---|---|---|---|---|---|---|---|---|
| 1 | 2026-12-05 | 28 (Moderate) | 24–32 | 19–38 | 24% | 16% | 0% | 97% |
| 2 | 2026-12-12 | 31 (Moderate) | 24–36 | 16–46 | 43% | 20% | 1% | 93% |
| 4 | 2026-12-26 | 33 (Moderate) | 23–42 | 13–55 | 54% | 22% | 1% | 85% |
| 8 | 2027-01-23 | 36 (Moderate) | 23–52 | 7–65 | 61% | 24% | 3% | 72% |

## Why (four-week horizon)

Expected change in points, by what is driving it:

- Where the reading sits relative to normal, and its recent momentum: **+3.6**
- How much of it is shock-driven (safety, geopolitics, disasters), which fades faster: **+1.8**
- How much of it is background pressure (cost of living, jobs, politics), which persists: **+0.9**

Largest single factors: public safety and unrest reading (+2.6); the hottest dimension (+1.9); the headline level (+1.5); political and institutional reading (+0.8).

## What has usually happened from here

Weeks since 2010 that showed the same band, and where the headline was afterwards:

| Band now | Weeks ahead | Weeks | Average then | Average later | Higher by 5+ | Lower by 5+ | High or Severe later | Below 50 later |
|---|---|---|---|---|---|---|---|---|
| Low | 2 | 142 | 9.9 | 17.1 | 36% | 13% | 1% | 93% |
| **Moderate** | 2 | 258 | 35.8 | 37.4 | 38% | 35% | 1% | 78% |
| Elevated | 2 | 297 | 64.6 | 60.7 | 22% | 41% | 8% | 23% |
| High | 2 | 146 | 87.6 | 85.8 | 11% | 28% | 82% | 0% |
| Severe | 2 | 38 | 97.7 | 96.1 | 0% | 11% | 100% | 0% |
| Low | 4 | 142 | 9.9 | 21.7 | 51% | 11% | 0% | 88% |
| **Moderate** | 4 | 258 | 35.8 | 39.3 | 45% | 36% | 2% | 68% |
| Elevated | 4 | 295 | 64.6 | 58.4 | 25% | 48% | 14% | 33% |
| High | 4 | 146 | 87.6 | 83.2 | 16% | 43% | 69% | 1% |
| Severe | 4 | 38 | 97.7 | 93.5 | 0% | 29% | 95% | 0% |
| Low | 8 | 142 | 9.9 | 31.1 | 67% | 11% | 0% | 75% |
| **Moderate** | 8 | 258 | 35.8 | 41.1 | 55% | 34% | 4% | 59% |
| Elevated | 8 | 291 | 64.6 | 55.7 | 31% | 54% | 20% | 42% |
| High | 8 | 146 | 87.6 | 76.9 | 21% | 55% | 55% | 12% |
| Severe | 8 | 38 | 97.7 | 91.2 | 0% | 53% | 92% | 0% |

## Track record (yearly-refit backtest, no look-ahead)

Mean absolute error in percentile points, 2010 onward. "Persistence" is the forecast that nothing changes.

| Weeks ahead | Weeks tested | Persistence error | Model error | Improvement | Direction right | Direction right when confident | Weeks that rose 5+ | Weeks that fell 5+ |
|---|---|---|---|---|---|---|---|---|
| 1.0 | 882.0 | 6.22 | 6.14 | +1% | 58% | 67% | 19% | 24% |
| 2.0 | 881.0 | 9.46 | 9.25 | +2% | 60% | 70% | 26% | 32% |
| 4.0 | 879.0 | 13.51 | 12.93 | +4% | 65% | 76% | 33% | 37% |
| 8.0 | 875.0 | 19.54 | 17.78 | +9% | 68% | 75% | 41% | 41% |

How to read this: the index is persistent, so the best one- or two-week forecast is close to the current reading. The model's edge grows with the horizon because it knows two things persistence doesn't: readings far above normal ease back, and anxiety driven by shocks fades faster than anxiety driven by background pressure. "Confident" means the quarter of weeks where the model expected the largest moves.

The model is half-weight ridge regression on the current level, recent momentum, and the six dimension readings with their four-week changes; it is refit every year on data up to that year. Forecasts are stored in `ai_index.forecasts` so they can be scored against what actually happened.

## Forecasts issued so far, scored

| Weeks ahead | Forecasts scored | Model error | Persistence error | Inside 80% range |
|---|---|---|---|---|
| 1 | 5 | 8.2 | 7.8 | 60% |
| 2 | 4 | 14.8 | 14.7 | 50% |
| 4 | 2 | 23.9 | 29.4 | 50% |

Most recent scored forecasts:

| Issued for week | Weeks ahead | Target week | Forecast | Actual | Error |
|---|---|---|---|---|---|
| 2026-10-24 | 1 | 2026-10-31 | 58 | 62 | -3.6 |
| 2026-10-24 | 2 | 2026-11-07 | 58 | 60 | -2.5 |
| 2026-10-24 | 4 | 2026-11-21 | 57 | 42 | +15.2 |
| 2026-10-31 | 1 | 2026-11-07 | 60 | 60 | +0.1 |
| 2026-10-31 | 2 | 2026-11-14 | 60 | 54 | +6.3 |
| 2026-10-31 | 4 | 2026-11-28 | 59 | 27 | +32.6 |
| 2026-11-07 | 1 | 2026-11-14 | 62 | 54 | +7.5 |
| 2026-11-07 | 2 | 2026-11-21 | 62 | 42 | +20.2 |
| 2026-11-14 | 1 | 2026-11-21 | 56 | 42 | +14.3 |
| 2026-11-14 | 2 | 2026-11-28 | 57 | 27 | +30.0 |
| 2026-11-21 | 1 | 2026-11-28 | 42 | 27 | +15.4 |
