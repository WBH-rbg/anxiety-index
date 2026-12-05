# Outlook from the week ending 2026-12-05

Current reading: **23 (Moderate)**. The table shows where a small statistical model expects the headline to be, with ranges taken from the model's own historical errors. Treat it as tendency, not prediction: at these horizons the model beats "no change" only modestly (see the track record below), and scheduled catalysts in `lookahead.md` can override any of it.

| Weeks ahead | Week ending | Expected | 50% range | 80% range | Chance up 5+ | Chance down 5+ | Chance High or Severe | Chance below 50 |
|---|---|---|---|---|---|---|---|---|
| 1 | 2026-12-12 | 25 (Moderate) | 21–28 | 16–35 | 24% | 17% | 0% | 98% |
| 2 | 2026-12-19 | 27 (Moderate) | 20–32 | 12–42 | 40% | 22% | 1% | 95% |
| 4 | 2027-01-02 | 28 (Moderate) | 19–38 | 8–51 | 51% | 24% | 1% | 89% |
| 8 | 2027-01-30 | 33 (Moderate) | 20–49 | 4–61 | 61% | 24% | 2% | 77% |

## Why (four-week horizon)

Expected change in points, by what is driving it:

- Where the reading sits relative to normal, and its recent momentum: **+3.7**
- How much of it is shock-driven (safety, geopolitics, disasters), which fades faster: **+1.4**
- How much of it is background pressure (cost of living, jobs, politics), which persists: **-0.1**

Largest single factors: the hottest dimension (+1.8); the headline level (+1.7); public safety and unrest reading (+1.7); distance from the 13-week average (-0.8).

## What has usually happened from here

Weeks since 2010 that showed the same band, and where the headline was afterwards:

| Band now | Weeks ahead | Weeks | Average then | Average later | Higher by 5+ | Lower by 5+ | High or Severe later | Below 50 later |
|---|---|---|---|---|---|---|---|---|
| Low | 2 | 142 | 9.9 | 17.1 | 36% | 12% | 1% | 93% |
| **Moderate** | 2 | 259 | 35.9 | 37.2 | 37% | 36% | 0% | 78% |
| Elevated | 2 | 297 | 64.6 | 60.8 | 23% | 40% | 9% | 23% |
| High | 2 | 146 | 87.6 | 85.8 | 11% | 29% | 82% | 0% |
| Severe | 2 | 38 | 97.7 | 96.1 | 0% | 11% | 100% | 0% |
| Low | 4 | 142 | 9.9 | 21.7 | 51% | 11% | 0% | 88% |
| **Moderate** | 4 | 258 | 35.9 | 39.2 | 45% | 36% | 2% | 68% |
| Elevated | 4 | 296 | 64.6 | 58.5 | 26% | 48% | 15% | 33% |
| High | 4 | 146 | 87.6 | 83.3 | 16% | 43% | 69% | 1% |
| Severe | 4 | 38 | 97.7 | 93.5 | 0% | 34% | 92% | 0% |
| Low | 8 | 142 | 9.9 | 31.1 | 67% | 11% | 0% | 75% |
| **Moderate** | 8 | 258 | 35.9 | 41.1 | 54% | 34% | 4% | 59% |
| Elevated | 8 | 292 | 64.6 | 55.5 | 31% | 54% | 21% | 43% |
| High | 8 | 146 | 87.6 | 77.0 | 21% | 58% | 55% | 12% |
| Severe | 8 | 38 | 97.7 | 91.2 | 0% | 53% | 92% | 0% |

## Track record (yearly-refit backtest, no look-ahead)

Mean absolute error in percentile points, 2010 onward. "Persistence" is the forecast that nothing changes.

| Weeks ahead | Weeks tested | Persistence error | Model error | Improvement | Direction right | Direction right when confident | Weeks that rose 5+ | Weeks that fell 5+ |
|---|---|---|---|---|---|---|---|---|
| 1.0 | 883.0 | 6.2 | 6.13 | +1% | 58% | 67% | 19% | 24% |
| 2.0 | 882.0 | 9.48 | 9.26 | +2% | 60% | 71% | 26% | 32% |
| 4.0 | 880.0 | 13.56 | 12.97 | +4% | 65% | 76% | 33% | 37% |
| 8.0 | 876.0 | 19.56 | 17.8 | +9% | 68% | 75% | 41% | 42% |

How to read this: the index is persistent, so the best one- or two-week forecast is close to the current reading. The model's edge grows with the horizon because it knows two things persistence doesn't: readings far above normal ease back, and anxiety driven by shocks fades faster than anxiety driven by background pressure. "Confident" means the quarter of weeks where the model expected the largest moves.

The model is half-weight ridge regression on the current level, recent momentum, and the six dimension readings with their four-week changes; it is refit every year on data up to that year. Forecasts are stored in `ai_index.forecasts` so they can be scored against what actually happened.

## Forecasts issued so far, scored

| Weeks ahead | Forecasts scored | Model error | Persistence error | Inside 80% range |
|---|---|---|---|---|
| 1 | 6 | 6.3 | 7.1 | 83% |
| 2 | 5 | 13.9 | 15.2 | 40% |
| 4 | 3 | 26.1 | 30.3 | 33% |

Most recent scored forecasts:

| Issued for week | Weeks ahead | Target week | Forecast | Actual | Error |
|---|---|---|---|---|---|
| 2026-10-24 | 4 | 2026-11-21 | 57 | 47 | +10.1 |
| 2026-10-31 | 1 | 2026-11-07 | 60 | 62 | -1.7 |
| 2026-10-31 | 2 | 2026-11-14 | 60 | 58 | +2.8 |
| 2026-10-31 | 4 | 2026-11-28 | 59 | 29 | +30.1 |
| 2026-11-07 | 1 | 2026-11-14 | 62 | 58 | +4.0 |
| 2026-11-07 | 2 | 2026-11-21 | 62 | 47 | +15.1 |
| 2026-11-07 | 4 | 2026-12-05 | 62 | 23 | +38.2 |
| 2026-11-14 | 1 | 2026-11-21 | 56 | 47 | +9.2 |
| 2026-11-14 | 2 | 2026-11-28 | 57 | 29 | +27.5 |
| 2026-11-21 | 1 | 2026-11-28 | 42 | 29 | +12.9 |
| 2026-11-21 | 2 | 2026-12-05 | 43 | 23 | +19.9 |
| 2026-11-28 | 1 | 2026-12-05 | 30 | 23 | +6.2 |
