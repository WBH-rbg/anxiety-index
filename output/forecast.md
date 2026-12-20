# Outlook from the week ending 2026-12-19

Current reading: **14 (Low)**. The table shows where a small statistical model expects the headline to be, with ranges taken from the model's own historical errors. Treat it as tendency, not prediction: at these horizons the model beats "no change" only modestly (see the track record below), and scheduled catalysts in `lookahead.md` can override any of it.

| Weeks ahead | Week ending | Expected | 50% range | 80% range | Chance up 5+ | Chance down 5+ | Chance High or Severe | Chance below 50 |
|---|---|---|---|---|---|---|---|---|
| 1 | 2026-12-26 | 16 (Low) | 12–19 | 7–26 | 26% | 16% | 0% | 99% |
| 2 | 2027-01-02 | 19 (Low) | 12–24 | 3–34 | 45% | 20% | 0% | 98% |
| 4 | 2027-01-16 | 22 (Moderate) | 12–31 | 1–44 | 59% | 20% | 0% | 94% |
| 8 | 2027-02-13 | 27 (Moderate) | 14–43 | 0–55 | 67% | 20% | 0% | 84% |

## Why (four-week horizon)

Expected change in points, by what is driving it:

- Where the reading sits relative to normal, and its recent momentum: **+5.4**
- How much of it is shock-driven (safety, geopolitics, disasters), which fades faster: **+2.5**
- How much of it is background pressure (cost of living, jobs, politics), which persists: **-0.3**

Largest single factors: the hottest dimension (+2.2); the headline level (+2.2); public safety and unrest reading (+2.0); geopolitical reading (+1.3).

## What has usually happened from here

Weeks since 2010 that showed the same band, and where the headline was afterwards:

| Band now | Weeks ahead | Weeks | Average then | Average later | Higher by 5+ | Lower by 5+ | High or Severe later | Below 50 later |
|---|---|---|---|---|---|---|---|---|
| **Low** | 2 | 142 | 9.9 | 17.1 | 36% | 13% | 1% | 93% |
| Moderate | 2 | 261 | 35.9 | 37.2 | 37% | 37% | 1% | 78% |
| Elevated | 2 | 298 | 64.7 | 60.8 | 22% | 41% | 8% | 23% |
| High | 2 | 145 | 87.6 | 85.9 | 11% | 29% | 82% | 0% |
| Severe | 2 | 38 | 97.7 | 96.1 | 0% | 11% | 100% | 0% |
| **Low** | 4 | 142 | 9.9 | 21.7 | 51% | 11% | 0% | 88% |
| Moderate | 4 | 259 | 35.9 | 39.3 | 43% | 36% | 2% | 68% |
| Elevated | 4 | 298 | 64.7 | 58.1 | 25% | 49% | 14% | 34% |
| High | 4 | 145 | 87.6 | 83.5 | 17% | 43% | 70% | 1% |
| Severe | 4 | 38 | 97.7 | 93.5 | 0% | 29% | 95% | 0% |
| **Low** | 8 | 142 | 9.9 | 31.1 | 67% | 11% | 0% | 75% |
| Moderate | 8 | 258 | 35.9 | 41.3 | 54% | 35% | 4% | 59% |
| Elevated | 8 | 295 | 64.7 | 55.1 | 30% | 55% | 20% | 43% |
| High | 8 | 145 | 87.6 | 77.2 | 21% | 55% | 56% | 11% |
| Severe | 8 | 38 | 97.7 | 91.2 | 0% | 53% | 92% | 0% |

## Track record (yearly-refit backtest, no look-ahead)

Mean absolute error in percentile points, 2010 onward. "Persistence" is the forecast that nothing changes.

| Weeks ahead | Weeks tested | Persistence error | Model error | Improvement | Direction right | Direction right when confident | Weeks that rose 5+ | Weeks that fell 5+ |
|---|---|---|---|---|---|---|---|---|
| 1.0 | 885.0 | 6.21 | 6.14 | +1% | 57% | 67% | 19% | 25% |
| 2.0 | 884.0 | 9.48 | 9.27 | +2% | 60% | 70% | 26% | 32% |
| 4.0 | 882.0 | 13.58 | 13.01 | +4% | 65% | 76% | 33% | 38% |
| 8.0 | 878.0 | 19.61 | 17.85 | +9% | 68% | 75% | 40% | 42% |

How to read this: the index is persistent, so the best one- or two-week forecast is close to the current reading. The model's edge grows with the horizon because it knows two things persistence doesn't: readings far above normal ease back, and anxiety driven by shocks fades faster than anxiety driven by background pressure. "Confident" means the quarter of weeks where the model expected the largest moves.

The model is half-weight ridge regression on the current level, recent momentum, and the six dimension readings with their four-week changes; it is refit every year on data up to that year. Forecasts are stored in `ai_index.forecasts` so they can be scored against what actually happened.

## Forecasts issued so far, scored

| Weeks ahead | Forecasts scored | Model error | Persistence error | Inside 80% range |
|---|---|---|---|---|
| 1 | 8 | 7.0 | 7.4 | 62% |
| 2 | 7 | 13.3 | 13.2 | 71% |
| 4 | 5 | 28.2 | 29.5 | 20% |
| 8 | 1 | 40.9 | 52.0 | 0% |

Most recent scored forecasts:

| Issued for week | Weeks ahead | Target week | Forecast | Actual | Error |
|---|---|---|---|---|---|
| 2026-11-07 | 4 | 2026-12-05 | 62 | 31 | +30.3 |
| 2026-11-14 | 1 | 2026-11-21 | 56 | 43 | +13.4 |
| 2026-11-14 | 2 | 2026-11-28 | 57 | 28 | +29.1 |
| 2026-11-14 | 4 | 2026-12-12 | 56 | 21 | +34.8 |
| 2026-11-21 | 1 | 2026-11-28 | 42 | 28 | +14.5 |
| 2026-11-21 | 2 | 2026-12-05 | 43 | 31 | +12.0 |
| 2026-11-21 | 4 | 2026-12-19 | 44 | 14 | +29.8 |
| 2026-11-28 | 1 | 2026-12-05 | 30 | 31 | -1.7 |
| 2026-11-28 | 2 | 2026-12-12 | 32 | 21 | +10.3 |
| 2026-12-05 | 1 | 2026-12-12 | 25 | 21 | +3.7 |
| 2026-12-05 | 2 | 2026-12-19 | 27 | 14 | +12.4 |
| 2026-12-12 | 1 | 2026-12-19 | 25 | 14 | +10.8 |
