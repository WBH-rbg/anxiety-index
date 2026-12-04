# Outlook from the week ending 2026-11-28

Current reading: **29 (Moderate)**. The table shows where a small statistical model expects the headline to be, with ranges taken from the model's own historical errors. Treat it as tendency, not prediction: at these horizons the model beats "no change" only modestly (see the track record below), and scheduled catalysts in `lookahead.md` can override any of it.

| Weeks ahead | Week ending | Expected | 50% range | 80% range | Chance up 5+ | Chance down 5+ | Chance High or Severe | Chance below 50 |
|---|---|---|---|---|---|---|---|---|
| 1 | 2026-12-05 | 30 (Moderate) | 26–34 | 21–40 | 22% | 18% | 0% | 96% |
| 2 | 2026-12-12 | 32 (Moderate) | 26–38 | 18–47 | 39% | 23% | 1% | 92% |
| 4 | 2026-12-26 | 34 (Moderate) | 24–44 | 14–56 | 50% | 25% | 2% | 84% |
| 8 | 2027-01-23 | 37 (Moderate) | 23–53 | 8–65 | 58% | 26% | 3% | 70% |

## Why (four-week horizon)

Expected change in points, by what is driving it:

- Where the reading sits relative to normal, and its recent momentum: **+2.3**
- How much of it is shock-driven (safety, geopolitics, disasters), which fades faster: **+1.7**
- How much of it is background pressure (cost of living, jobs, politics), which persists: **+0.7**

Largest single factors: public safety and unrest reading (+2.6); the headline level (+1.3); political and institutional reading (+0.9); the hottest dimension (+0.9).

## What has usually happened from here

Weeks since 2010 that showed the same band, and where the headline was afterwards:

| Band now | Weeks ahead | Weeks | Average then | Average later | Higher by 5+ | Lower by 5+ | High or Severe later | Below 50 later |
|---|---|---|---|---|---|---|---|---|
| Low | 2 | 142 | 9.9 | 17.1 | 36% | 13% | 1% | 93% |
| **Moderate** | 2 | 258 | 35.9 | 37.5 | 38% | 36% | 1% | 77% |
| Elevated | 2 | 298 | 64.7 | 60.7 | 22% | 42% | 8% | 23% |
| High | 2 | 145 | 87.7 | 85.9 | 12% | 29% | 81% | 0% |
| Severe | 2 | 38 | 97.7 | 96.1 | 0% | 11% | 100% | 0% |
| Low | 4 | 142 | 9.9 | 21.7 | 51% | 11% | 0% | 88% |
| **Moderate** | 4 | 258 | 35.9 | 39.4 | 45% | 36% | 2% | 68% |
| Elevated | 4 | 296 | 64.7 | 58.4 | 26% | 48% | 14% | 33% |
| High | 4 | 145 | 87.7 | 83.5 | 17% | 43% | 69% | 1% |
| Severe | 4 | 38 | 97.7 | 93.6 | 0% | 29% | 95% | 0% |
| Low | 8 | 142 | 9.9 | 31.1 | 67% | 11% | 0% | 75% |
| **Moderate** | 8 | 258 | 35.9 | 41.2 | 53% | 34% | 4% | 59% |
| Elevated | 8 | 292 | 64.7 | 55.6 | 30% | 54% | 20% | 43% |
| High | 8 | 145 | 87.7 | 77.2 | 21% | 55% | 55% | 11% |
| Severe | 8 | 38 | 97.7 | 91.1 | 0% | 53% | 92% | 0% |

## Track record (yearly-refit backtest, no look-ahead)

Mean absolute error in percentile points, 2010 onward. "Persistence" is the forecast that nothing changes.

| Weeks ahead | Weeks tested | Persistence error | Model error | Improvement | Direction right | Direction right when confident | Weeks that rose 5+ | Weeks that fell 5+ |
|---|---|---|---|---|---|---|---|---|
| 1.0 | 882.0 | 6.24 | 6.17 | +1% | 57% | 67% | 19% | 24% |
| 2.0 | 881.0 | 9.48 | 9.26 | +2% | 60% | 70% | 27% | 32% |
| 4.0 | 879.0 | 13.49 | 12.91 | +4% | 65% | 77% | 33% | 37% |
| 8.0 | 875.0 | 19.54 | 17.78 | +9% | 68% | 75% | 40% | 41% |

How to read this: the index is persistent, so the best one- or two-week forecast is close to the current reading. The model's edge grows with the horizon because it knows two things persistence doesn't: readings far above normal ease back, and anxiety driven by shocks fades faster than anxiety driven by background pressure. "Confident" means the quarter of weeks where the model expected the largest moves.

The model is half-weight ridge regression on the current level, recent momentum, and the six dimension readings with their four-week changes; it is refit every year on data up to that year. Forecasts are stored in `ai_index.forecasts` so they can be scored against what actually happened.

## Forecasts issued so far, scored

| Weeks ahead | Forecasts scored | Model error | Persistence error | Inside 80% range |
|---|---|---|---|---|
| 1 | 5 | 6.5 | 7.4 | 60% |
| 2 | 4 | 12.6 | 13.3 | 50% |
| 4 | 2 | 20.6 | 26.5 | 50% |

Most recent scored forecasts:

| Issued for week | Weeks ahead | Target week | Forecast | Actual | Error |
|---|---|---|---|---|---|
| 2026-10-24 | 1 | 2026-10-31 | 58 | 62 | -3.7 |
| 2026-10-24 | 2 | 2026-11-07 | 58 | 61 | -3.7 |
| 2026-10-24 | 4 | 2026-11-21 | 57 | 46 | +11.0 |
| 2026-10-31 | 1 | 2026-11-07 | 60 | 61 | -1.1 |
| 2026-10-31 | 2 | 2026-11-14 | 60 | 57 | +3.3 |
| 2026-10-31 | 4 | 2026-11-28 | 59 | 29 | +30.1 |
| 2026-11-07 | 1 | 2026-11-14 | 62 | 57 | +4.5 |
| 2026-11-07 | 2 | 2026-11-21 | 62 | 46 | +16.0 |
| 2026-11-14 | 1 | 2026-11-21 | 56 | 46 | +10.1 |
| 2026-11-14 | 2 | 2026-11-28 | 57 | 29 | +27.5 |
| 2026-11-21 | 1 | 2026-11-28 | 42 | 29 | +12.9 |
