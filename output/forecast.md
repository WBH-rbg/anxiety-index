# Outlook from the week ending 2026-12-12

Current reading: **23 (Moderate)**. The table shows where a small statistical model expects the headline to be, with ranges taken from the model's own historical errors. Treat it as tendency, not prediction: at these horizons the model beats "no change" only modestly (see the track record below), and scheduled catalysts in `lookahead.md` can override any of it.

| Weeks ahead | Week ending | Expected | 50% range | 80% range | Chance up 5+ | Chance down 5+ | Chance High or Severe | Chance below 50 |
|---|---|---|---|---|---|---|---|---|
| 1 | 2026-12-19 | 25 (Moderate) | 21–28 | 16–35 | 25% | 16% | 0% | 98% |
| 2 | 2026-12-26 | 28 (Moderate) | 21–34 | 13–43 | 45% | 20% | 1% | 95% |
| 4 | 2027-01-09 | 31 (Moderate) | 21–40 | 10–53 | 58% | 20% | 1% | 87% |
| 8 | 2027-02-06 | 35 (Moderate) | 22–51 | 6–64 | 65% | 21% | 3% | 73% |

## Why (four-week horizon)

Expected change in points, by what is driving it:

- Where the reading sits relative to normal, and its recent momentum: **+4.2**
- How much of it is shock-driven (safety, geopolitics, disasters), which fades faster: **+2.3**
- How much of it is background pressure (cost of living, jobs, politics), which persists: **+0.7**

Largest single factors: public safety and unrest reading (+2.1); the hottest dimension (+2.1); the headline level (+1.6); distance from the 13-week average (-0.7).

## What has usually happened from here

Weeks since 2010 that showed the same band, and where the headline was afterwards:

| Band now | Weeks ahead | Weeks | Average then | Average later | Higher by 5+ | Lower by 5+ | High or Severe later | Below 50 later |
|---|---|---|---|---|---|---|---|---|
| Low | 2 | 142 | 9.9 | 17.1 | 36% | 12% | 1% | 93% |
| **Moderate** | 2 | 260 | 35.9 | 37.4 | 37% | 36% | 1% | 77% |
| Elevated | 2 | 298 | 64.6 | 60.7 | 22% | 42% | 9% | 23% |
| High | 2 | 145 | 87.6 | 85.9 | 11% | 30% | 81% | 0% |
| Severe | 2 | 38 | 97.7 | 96.1 | 0% | 11% | 100% | 0% |
| Low | 4 | 142 | 9.9 | 21.7 | 51% | 11% | 0% | 88% |
| **Moderate** | 4 | 258 | 35.9 | 39.3 | 44% | 36% | 2% | 68% |
| Elevated | 4 | 298 | 64.6 | 58.2 | 26% | 49% | 14% | 34% |
| High | 4 | 145 | 87.6 | 83.5 | 16% | 43% | 69% | 1% |
| Severe | 4 | 38 | 97.7 | 93.4 | 0% | 29% | 95% | 0% |
| Low | 8 | 142 | 9.9 | 31.1 | 67% | 11% | 0% | 75% |
| **Moderate** | 8 | 258 | 35.9 | 41.1 | 53% | 34% | 4% | 59% |
| Elevated | 8 | 294 | 64.7 | 55.4 | 31% | 54% | 20% | 43% |
| High | 8 | 145 | 87.6 | 77.2 | 21% | 54% | 55% | 12% |
| Severe | 8 | 38 | 97.7 | 91.2 | 0% | 50% | 92% | 0% |

## Track record (yearly-refit backtest, no look-ahead)

Mean absolute error in percentile points, 2010 onward. "Persistence" is the forecast that nothing changes.

| Weeks ahead | Weeks tested | Persistence error | Model error | Improvement | Direction right | Direction right when confident | Weeks that rose 5+ | Weeks that fell 5+ |
|---|---|---|---|---|---|---|---|---|
| 1.0 | 884.0 | 6.19 | 6.11 | +1% | 58% | 68% | 18% | 24% |
| 2.0 | 883.0 | 9.47 | 9.26 | +2% | 60% | 70% | 26% | 32% |
| 4.0 | 881.0 | 13.54 | 12.97 | +4% | 65% | 76% | 33% | 37% |
| 8.0 | 877.0 | 19.57 | 17.81 | +9% | 68% | 74% | 40% | 41% |

How to read this: the index is persistent, so the best one- or two-week forecast is close to the current reading. The model's edge grows with the horizon because it knows two things persistence doesn't: readings far above normal ease back, and anxiety driven by shocks fades faster than anxiety driven by background pressure. "Confident" means the quarter of weeks where the model expected the largest moves.

The model is half-weight ridge regression on the current level, recent momentum, and the six dimension readings with their four-week changes; it is refit every year on data up to that year. Forecasts are stored in `ai_index.forecasts` so they can be scored against what actually happened.

## Forecasts issued so far, scored

| Weeks ahead | Forecasts scored | Model error | Persistence error | Inside 80% range |
|---|---|---|---|---|
| 1 | 7 | 6.1 | 7.1 | 71% |
| 2 | 6 | 13.5 | 12.4 | 67% |
| 4 | 4 | 27.9 | 29.9 | 25% |

Most recent scored forecasts:

| Issued for week | Weeks ahead | Target week | Forecast | Actual | Error |
|---|---|---|---|---|---|
| 2026-10-31 | 4 | 2026-11-28 | 59 | 27 | +32.7 |
| 2026-11-07 | 1 | 2026-11-14 | 62 | 53 | +8.2 |
| 2026-11-07 | 2 | 2026-11-21 | 62 | 42 | +19.6 |
| 2026-11-07 | 4 | 2026-12-05 | 62 | 30 | +31.7 |
| 2026-11-14 | 1 | 2026-11-21 | 56 | 42 | +13.7 |
| 2026-11-14 | 2 | 2026-11-28 | 57 | 27 | +30.1 |
| 2026-11-14 | 4 | 2026-12-12 | 56 | 23 | +32.8 |
| 2026-11-21 | 1 | 2026-11-28 | 42 | 27 | +15.5 |
| 2026-11-21 | 2 | 2026-12-05 | 43 | 30 | +13.4 |
| 2026-11-28 | 1 | 2026-12-05 | 30 | 30 | -0.3 |
| 2026-11-28 | 2 | 2026-12-12 | 32 | 23 | +8.3 |
| 2026-12-05 | 1 | 2026-12-12 | 25 | 23 | +1.7 |
