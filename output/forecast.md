# Outlook from the week ending 2026-12-05

Current reading: **23 (Moderate)**. The table shows where a small statistical model expects the headline to be, with ranges taken from the model's own historical errors. Treat it as tendency, not prediction: at these horizons the model beats "no change" only modestly (see the track record below), and scheduled catalysts in `lookahead.md` can override any of it.

| Weeks ahead | Week ending | Expected | 50% range | 80% range | Chance up 5+ | Chance down 5+ | Chance High or Severe | Chance below 50 |
|---|---|---|---|---|---|---|---|---|
| 1 | 2026-12-12 | 24 (Moderate) | 20–28 | 15–34 | 24% | 17% | 0% | 98% |
| 2 | 2026-12-19 | 26 (Moderate) | 19–32 | 11–41 | 39% | 23% | 0% | 96% |
| 4 | 2027-01-02 | 28 (Moderate) | 18–37 | 7–50 | 50% | 25% | 0% | 90% |
| 8 | 2027-01-30 | 32 (Moderate) | 18–48 | 2–61 | 60% | 24% | 2% | 78% |

## Why (four-week horizon)

Expected change in points, by what is driving it:

- Where the reading sits relative to normal, and its recent momentum: **+3.6**
- How much of it is shock-driven (safety, geopolitics, disasters), which fades faster: **+1.3**
- How much of it is background pressure (cost of living, jobs, politics), which persists: **-0.1**

Largest single factors: the headline level (+1.7); the hottest dimension (+1.6); public safety and unrest reading (+1.4); distance from the 13-week average (-0.7).

## What has usually happened from here

Weeks since 2010 that showed the same band, and where the headline was afterwards:

| Band now | Weeks ahead | Weeks | Average then | Average later | Higher by 5+ | Lower by 5+ | High or Severe later | Below 50 later |
|---|---|---|---|---|---|---|---|---|
| Low | 2 | 141 | 9.8 | 16.7 | 35% | 13% | 1% | 94% |
| **Moderate** | 2 | 260 | 35.8 | 37.4 | 38% | 36% | 0% | 77% |
| Elevated | 2 | 298 | 64.7 | 60.8 | 22% | 42% | 9% | 23% |
| High | 2 | 145 | 87.6 | 85.9 | 11% | 30% | 82% | 0% |
| Severe | 2 | 38 | 97.7 | 96.1 | 0% | 11% | 100% | 0% |
| Low | 4 | 141 | 9.8 | 21.5 | 51% | 11% | 0% | 88% |
| **Moderate** | 4 | 259 | 35.8 | 39.4 | 45% | 36% | 2% | 68% |
| Elevated | 4 | 297 | 64.7 | 58.3 | 25% | 49% | 14% | 34% |
| High | 4 | 145 | 87.6 | 83.5 | 16% | 43% | 70% | 1% |
| Severe | 4 | 38 | 97.7 | 93.5 | 0% | 32% | 95% | 0% |
| Low | 8 | 141 | 9.8 | 30.8 | 67% | 11% | 0% | 76% |
| **Moderate** | 8 | 259 | 35.8 | 41.1 | 53% | 34% | 4% | 59% |
| Elevated | 8 | 293 | 64.7 | 55.5 | 31% | 54% | 20% | 43% |
| High | 8 | 145 | 87.6 | 77.2 | 21% | 55% | 56% | 11% |
| Severe | 8 | 38 | 97.7 | 91.2 | 0% | 53% | 92% | 0% |

## Track record (yearly-refit backtest, no look-ahead)

Mean absolute error in percentile points, 2010 onward. "Persistence" is the forecast that nothing changes.

| Weeks ahead | Weeks tested | Persistence error | Model error | Improvement | Direction right | Direction right when confident | Weeks that rose 5+ | Weeks that fell 5+ |
|---|---|---|---|---|---|---|---|---|
| 1.0 | 883.0 | 6.21 | 6.14 | +1% | 58% | 66% | 19% | 24% |
| 2.0 | 882.0 | 9.47 | 9.25 | +2% | 60% | 71% | 26% | 32% |
| 4.0 | 880.0 | 13.55 | 12.97 | +4% | 65% | 76% | 33% | 38% |
| 8.0 | 876.0 | 19.55 | 17.79 | +9% | 68% | 74% | 41% | 42% |

How to read this: the index is persistent, so the best one- or two-week forecast is close to the current reading. The model's edge grows with the horizon because it knows two things persistence doesn't: readings far above normal ease back, and anxiety driven by shocks fades faster than anxiety driven by background pressure. "Confident" means the quarter of weeks where the model expected the largest moves.

The model is half-weight ridge regression on the current level, recent momentum, and the six dimension readings with their four-week changes; it is refit every year on data up to that year. Forecasts are stored in `ai_index.forecasts` so they can be scored against what actually happened.

## Forecasts issued so far, scored

| Weeks ahead | Forecasts scored | Model error | Persistence error | Inside 80% range |
|---|---|---|---|---|
| 1 | 6 | 7.7 | 7.2 | 67% |
| 2 | 5 | 15.6 | 15.6 | 40% |
| 4 | 3 | 28.2 | 31.7 | 33% |

Most recent scored forecasts:

| Issued for week | Weeks ahead | Target week | Forecast | Actual | Error |
|---|---|---|---|---|---|
| 2026-10-24 | 4 | 2026-11-21 | 57 | 43 | +13.8 |
| 2026-10-31 | 1 | 2026-11-07 | 60 | 60 | +0.1 |
| 2026-10-31 | 2 | 2026-11-14 | 60 | 54 | +6.7 |
| 2026-10-31 | 4 | 2026-11-28 | 59 | 27 | +32.2 |
| 2026-11-07 | 1 | 2026-11-14 | 62 | 54 | +7.9 |
| 2026-11-07 | 2 | 2026-11-21 | 62 | 43 | +18.8 |
| 2026-11-07 | 4 | 2026-12-05 | 62 | 23 | +38.7 |
| 2026-11-14 | 1 | 2026-11-21 | 56 | 43 | +12.9 |
| 2026-11-14 | 2 | 2026-11-28 | 57 | 27 | +29.6 |
| 2026-11-21 | 1 | 2026-11-28 | 42 | 27 | +15.0 |
| 2026-11-21 | 2 | 2026-12-05 | 43 | 23 | +20.4 |
| 2026-11-28 | 1 | 2026-12-05 | 30 | 23 | +6.7 |
