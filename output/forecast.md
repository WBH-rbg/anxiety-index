# Outlook from the week ending 2026-12-19

Current reading: **25 (Moderate)**. The table shows where a small statistical model expects the headline to be, with ranges taken from the model's own historical errors. Treat it as tendency, not prediction: at these horizons the model beats "no change" only modestly (see the track record below), and scheduled catalysts in `lookahead.md` can override any of it.

| Weeks ahead | Week ending | Expected | 50% range | 80% range | Chance up 5+ | Chance down 5+ | Chance High or Severe | Chance below 50 |
|---|---|---|---|---|---|---|---|---|
| 1 | 2026-12-26 | 27 (Moderate) | 22–30 | 18–37 | 24% | 17% | 0% | 98% |
| 2 | 2027-01-02 | 28 (Moderate) | 22–34 | 13–44 | 40% | 22% | 1% | 94% |
| 4 | 2027-01-16 | 31 (Moderate) | 21–41 | 11–53 | 52% | 23% | 1% | 87% |
| 8 | 2027-02-13 | 35 (Moderate) | 22–51 | 6–64 | 62% | 23% | 3% | 73% |

## Why (four-week horizon)

Expected change in points, by what is driving it:

- Where the reading sits relative to normal, and its recent momentum: **+3.0**
- How much of it is shock-driven (safety, geopolitics, disasters), which fades faster: **+2.5**
- How much of it is background pressure (cost of living, jobs, politics), which persists: **+0.3**

Largest single factors: public safety and unrest reading (+2.1); the headline level (+1.5); political and institutional reading (+1.4); geopolitical reading (+1.1).

## What has usually happened from here

Weeks since 2010 that showed the same band, and where the headline was afterwards:

| Band now | Weeks ahead | Weeks | Average then | Average later | Higher by 5+ | Lower by 5+ | High or Severe later | Below 50 later |
|---|---|---|---|---|---|---|---|---|
| Low | 2 | 142 | 9.9 | 17.1 | 36% | 13% | 1% | 93% |
| **Moderate** | 2 | 261 | 35.9 | 37.4 | 38% | 37% | 1% | 77% |
| Elevated | 2 | 297 | 64.6 | 60.6 | 22% | 42% | 8% | 24% |
| High | 2 | 146 | 87.6 | 85.8 | 11% | 29% | 82% | 0% |
| Severe | 2 | 38 | 97.7 | 96.1 | 0% | 11% | 100% | 0% |
| Low | 4 | 142 | 9.9 | 21.7 | 51% | 11% | 0% | 88% |
| **Moderate** | 4 | 259 | 35.9 | 39.5 | 44% | 36% | 2% | 68% |
| Elevated | 4 | 297 | 64.6 | 58.1 | 26% | 49% | 14% | 34% |
| High | 4 | 146 | 87.6 | 83.3 | 16% | 43% | 69% | 1% |
| Severe | 4 | 38 | 97.7 | 93.5 | 0% | 32% | 92% | 0% |
| Low | 8 | 142 | 9.9 | 31.1 | 67% | 11% | 0% | 75% |
| **Moderate** | 8 | 258 | 35.9 | 41.2 | 53% | 34% | 4% | 59% |
| Elevated | 8 | 294 | 64.7 | 55.2 | 30% | 54% | 20% | 43% |
| High | 8 | 146 | 87.6 | 77.1 | 21% | 57% | 55% | 12% |
| Severe | 8 | 38 | 97.7 | 91.2 | 0% | 53% | 92% | 0% |

## Track record (yearly-refit backtest, no look-ahead)

Mean absolute error in percentile points, 2010 onward. "Persistence" is the forecast that nothing changes.

| Weeks ahead | Weeks tested | Persistence error | Model error | Improvement | Direction right | Direction right when confident | Weeks that rose 5+ | Weeks that fell 5+ |
|---|---|---|---|---|---|---|---|---|
| 1.0 | 885.0 | 6.21 | 6.13 | +1% | 58% | 68% | 19% | 25% |
| 2.0 | 884.0 | 9.47 | 9.27 | +2% | 59% | 71% | 26% | 33% |
| 4.0 | 882.0 | 13.56 | 13.0 | +4% | 65% | 75% | 33% | 37% |
| 8.0 | 878.0 | 19.57 | 17.82 | +9% | 68% | 75% | 40% | 42% |

How to read this: the index is persistent, so the best one- or two-week forecast is close to the current reading. The model's edge grows with the horizon because it knows two things persistence doesn't: readings far above normal ease back, and anxiety driven by shocks fades faster than anxiety driven by background pressure. "Confident" means the quarter of weeks where the model expected the largest moves.

The model is half-weight ridge regression on the current level, recent momentum, and the six dimension readings with their four-week changes; it is refit every year on data up to that year. Forecasts are stored in `ai_index.forecasts` so they can be scored against what actually happened.

## Forecasts issued so far, scored

| Weeks ahead | Forecasts scored | Model error | Persistence error | Inside 80% range |
|---|---|---|---|---|
| 1 | 8 | 5.8 | 6.9 | 75% |
| 2 | 7 | 11.9 | 11.6 | 71% |
| 4 | 5 | 26.4 | 27.4 | 40% |
| 8 | 1 | 29.8 | 41.0 | 0% |

Most recent scored forecasts:

| Issued for week | Weeks ahead | Target week | Forecast | Actual | Error |
|---|---|---|---|---|---|
| 2026-11-07 | 4 | 2026-12-05 | 62 | 31 | +30.7 |
| 2026-11-14 | 1 | 2026-11-21 | 56 | 41 | +15.3 |
| 2026-11-14 | 2 | 2026-11-28 | 57 | 28 | +29.2 |
| 2026-11-14 | 4 | 2026-12-12 | 56 | 22 | +34.6 |
| 2026-11-21 | 1 | 2026-11-28 | 42 | 28 | +14.6 |
| 2026-11-21 | 2 | 2026-12-05 | 43 | 31 | +12.4 |
| 2026-11-21 | 4 | 2026-12-19 | 44 | 25 | +18.7 |
| 2026-11-28 | 1 | 2026-12-05 | 30 | 31 | -1.3 |
| 2026-11-28 | 2 | 2026-12-12 | 32 | 22 | +10.1 |
| 2026-12-05 | 1 | 2026-12-12 | 25 | 22 | +3.5 |
| 2026-12-05 | 2 | 2026-12-19 | 27 | 25 | +1.3 |
| 2026-12-12 | 1 | 2026-12-19 | 25 | 25 | -0.3 |
