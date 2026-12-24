# Outlook from the week ending 2026-12-19

Current reading: **26 (Moderate)**. The table shows where a small statistical model expects the headline to be, with ranges taken from the model's own historical errors. Treat it as tendency, not prediction: at these horizons the model beats "no change" only modestly (see the track record below), and scheduled catalysts in `lookahead.md` can override any of it.

| Weeks ahead | Week ending | Expected | 50% range | 80% range | Chance up 5+ | Chance down 5+ | Chance High or Severe | Chance below 50 |
|---|---|---|---|---|---|---|---|---|
| 1 | 2026-12-26 | 28 (Moderate) | 24–31 | 18–38 | 24% | 17% | 0% | 97% |
| 2 | 2027-01-02 | 30 (Moderate) | 23–35 | 14–45 | 40% | 22% | 1% | 94% |
| 4 | 2027-01-16 | 32 (Moderate) | 22–42 | 12–54 | 51% | 23% | 1% | 87% |
| 8 | 2027-02-13 | 36 (Moderate) | 23–52 | 6–64 | 61% | 24% | 3% | 71% |

## Why (four-week horizon)

Expected change in points, by what is driving it:

- Where the reading sits relative to normal, and its recent momentum: **+2.9**
- How much of it is shock-driven (safety, geopolitics, disasters), which fades faster: **+2.5**
- How much of it is background pressure (cost of living, jobs, politics), which persists: **+0.3**

Largest single factors: public safety and unrest reading (+2.1); the headline level (+1.4); political and institutional reading (+1.4); geopolitical reading (+1.1).

## What has usually happened from here

Weeks since 2010 that showed the same band, and where the headline was afterwards:

| Band now | Weeks ahead | Weeks | Average then | Average later | Higher by 5+ | Lower by 5+ | High or Severe later | Below 50 later |
|---|---|---|---|---|---|---|---|---|
| Low | 2 | 142 | 9.9 | 17.1 | 36% | 12% | 1% | 93% |
| **Moderate** | 2 | 261 | 35.9 | 37.3 | 38% | 36% | 1% | 78% |
| Elevated | 2 | 297 | 64.6 | 60.7 | 23% | 42% | 8% | 23% |
| High | 2 | 146 | 87.6 | 85.8 | 12% | 29% | 82% | 0% |
| Severe | 2 | 38 | 97.7 | 96.1 | 0% | 11% | 100% | 0% |
| Low | 4 | 142 | 9.9 | 21.7 | 51% | 11% | 0% | 88% |
| **Moderate** | 4 | 259 | 35.9 | 39.4 | 44% | 36% | 2% | 68% |
| Elevated | 4 | 297 | 64.6 | 58.1 | 25% | 49% | 14% | 34% |
| High | 4 | 146 | 87.6 | 83.3 | 16% | 43% | 69% | 1% |
| Severe | 4 | 38 | 97.7 | 93.5 | 0% | 29% | 92% | 0% |
| Low | 8 | 142 | 9.9 | 31.1 | 67% | 11% | 0% | 75% |
| **Moderate** | 8 | 258 | 35.9 | 41.1 | 54% | 34% | 4% | 59% |
| Elevated | 8 | 294 | 64.7 | 55.4 | 31% | 54% | 20% | 43% |
| High | 8 | 146 | 87.6 | 77.1 | 21% | 55% | 55% | 12% |
| Severe | 8 | 38 | 97.7 | 91.2 | 0% | 53% | 92% | 0% |

## Track record (yearly-refit backtest, no look-ahead)

Mean absolute error in percentile points, 2010 onward. "Persistence" is the forecast that nothing changes.

| Weeks ahead | Weeks tested | Persistence error | Model error | Improvement | Direction right | Direction right when confident | Weeks that rose 5+ | Weeks that fell 5+ |
|---|---|---|---|---|---|---|---|---|
| 1.0 | 885.0 | 6.22 | 6.15 | +1% | 58% | 67% | 19% | 25% |
| 2.0 | 884.0 | 9.47 | 9.27 | +2% | 59% | 71% | 26% | 33% |
| 4.0 | 882.0 | 13.55 | 12.97 | +4% | 65% | 76% | 33% | 37% |
| 8.0 | 878.0 | 19.55 | 17.8 | +9% | 67% | 75% | 40% | 42% |

How to read this: the index is persistent, so the best one- or two-week forecast is close to the current reading. The model's edge grows with the horizon because it knows two things persistence doesn't: readings far above normal ease back, and anxiety driven by shocks fades faster than anxiety driven by background pressure. "Confident" means the quarter of weeks where the model expected the largest moves.

The model is half-weight ridge regression on the current level, recent momentum, and the six dimension readings with their four-week changes; it is refit every year on data up to that year. Forecasts are stored in `ai_index.forecasts` so they can be scored against what actually happened.

## Forecasts issued so far, scored

| Weeks ahead | Forecasts scored | Model error | Persistence error | Inside 80% range |
|---|---|---|---|---|
| 1 | 8 | 5.9 | 7.0 | 75% |
| 2 | 7 | 11.6 | 11.3 | 71% |
| 4 | 5 | 25.8 | 26.9 | 40% |
| 8 | 1 | 28.7 | 39.8 | 100% |

Most recent scored forecasts:

| Issued for week | Weeks ahead | Target week | Forecast | Actual | Error |
|---|---|---|---|---|---|
| 2026-11-07 | 4 | 2026-12-05 | 62 | 32 | +30.0 |
| 2026-11-14 | 1 | 2026-11-21 | 56 | 41 | +15.3 |
| 2026-11-14 | 2 | 2026-11-28 | 57 | 28 | +28.9 |
| 2026-11-14 | 4 | 2026-12-12 | 56 | 22 | +33.9 |
| 2026-11-21 | 1 | 2026-11-28 | 42 | 28 | +14.3 |
| 2026-11-21 | 2 | 2026-12-05 | 43 | 32 | +11.7 |
| 2026-11-21 | 4 | 2026-12-19 | 44 | 26 | +17.6 |
| 2026-11-28 | 1 | 2026-12-05 | 30 | 32 | -2.0 |
| 2026-11-28 | 2 | 2026-12-12 | 32 | 22 | +9.4 |
| 2026-12-05 | 1 | 2026-12-12 | 25 | 22 | +2.8 |
| 2026-12-05 | 2 | 2026-12-19 | 27 | 26 | +0.2 |
| 2026-12-12 | 1 | 2026-12-19 | 25 | 26 | -1.4 |
