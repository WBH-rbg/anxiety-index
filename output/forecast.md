# Outlook from the week ending 2026-12-19

Current reading: **15 (Low)**. The table shows where a small statistical model expects the headline to be, with ranges taken from the model's own historical errors. Treat it as tendency, not prediction: at these horizons the model beats "no change" only modestly (see the track record below), and scheduled catalysts in `lookahead.md` can override any of it.

| Weeks ahead | Week ending | Expected | 50% range | 80% range | Chance up 5+ | Chance down 5+ | Chance High or Severe | Chance below 50 |
|---|---|---|---|---|---|---|---|---|
| 1 | 2026-12-26 | 17 (Low) | 12–20 | 7–26 | 26% | 16% | 0% | 99% |
| 2 | 2027-01-02 | 19 (Low) | 12–25 | 4–34 | 45% | 20% | 0% | 98% |
| 4 | 2027-01-16 | 22 (Moderate) | 12–32 | 2–45 | 59% | 20% | 0% | 94% |
| 8 | 2027-02-13 | 28 (Moderate) | 14–44 | 0–56 | 67% | 20% | 0% | 83% |

## Why (four-week horizon)

Expected change in points, by what is driving it:

- Where the reading sits relative to normal, and its recent momentum: **+5.3**
- How much of it is shock-driven (safety, geopolitics, disasters), which fades faster: **+2.5**
- How much of it is background pressure (cost of living, jobs, politics), which persists: **-0.2**

Largest single factors: the hottest dimension (+2.2); the headline level (+2.2); public safety and unrest reading (+2.1); geopolitical reading (+1.3).

## What has usually happened from here

Weeks since 2010 that showed the same band, and where the headline was afterwards:

| Band now | Weeks ahead | Weeks | Average then | Average later | Higher by 5+ | Lower by 5+ | High or Severe later | Below 50 later |
|---|---|---|---|---|---|---|---|---|
| **Low** | 2 | 142 | 9.9 | 17.1 | 36% | 12% | 1% | 93% |
| Moderate | 2 | 261 | 35.9 | 37.2 | 37% | 36% | 0% | 77% |
| Elevated | 2 | 297 | 64.6 | 60.8 | 23% | 41% | 8% | 24% |
| High | 2 | 146 | 87.6 | 85.8 | 11% | 29% | 82% | 0% |
| Severe | 2 | 38 | 97.7 | 96.1 | 0% | 11% | 100% | 0% |
| **Low** | 4 | 142 | 9.9 | 21.7 | 51% | 11% | 0% | 88% |
| Moderate | 4 | 259 | 35.9 | 39.1 | 43% | 36% | 2% | 68% |
| Elevated | 4 | 297 | 64.6 | 58.3 | 26% | 48% | 14% | 34% |
| High | 4 | 146 | 87.6 | 83.3 | 16% | 43% | 69% | 1% |
| Severe | 4 | 38 | 97.7 | 93.5 | 0% | 29% | 95% | 0% |
| **Low** | 8 | 142 | 9.9 | 31.1 | 67% | 11% | 0% | 75% |
| Moderate | 8 | 258 | 35.9 | 41.1 | 54% | 34% | 4% | 59% |
| Elevated | 8 | 294 | 64.7 | 55.3 | 31% | 54% | 20% | 43% |
| High | 8 | 146 | 87.6 | 77.0 | 21% | 56% | 55% | 12% |
| Severe | 8 | 38 | 97.7 | 91.2 | 0% | 53% | 92% | 0% |

## Track record (yearly-refit backtest, no look-ahead)

Mean absolute error in percentile points, 2010 onward. "Persistence" is the forecast that nothing changes.

| Weeks ahead | Weeks tested | Persistence error | Model error | Improvement | Direction right | Direction right when confident | Weeks that rose 5+ | Weeks that fell 5+ |
|---|---|---|---|---|---|---|---|---|
| 1.0 | 885.0 | 6.2 | 6.14 | +1% | 58% | 67% | 19% | 25% |
| 2.0 | 884.0 | 9.47 | 9.27 | +2% | 60% | 70% | 26% | 32% |
| 4.0 | 882.0 | 13.55 | 12.98 | +4% | 65% | 76% | 32% | 37% |
| 8.0 | 878.0 | 19.6 | 17.83 | +9% | 68% | 74% | 41% | 42% |

How to read this: the index is persistent, so the best one- or two-week forecast is close to the current reading. The model's edge grows with the horizon because it knows two things persistence doesn't: readings far above normal ease back, and anxiety driven by shocks fades faster than anxiety driven by background pressure. "Confident" means the quarter of weeks where the model expected the largest moves.

The model is half-weight ridge regression on the current level, recent momentum, and the six dimension readings with their four-week changes; it is refit every year on data up to that year. Forecasts are stored in `ai_index.forecasts` so they can be scored against what actually happened.

## Forecasts issued so far, scored

| Weeks ahead | Forecasts scored | Model error | Persistence error | Inside 80% range |
|---|---|---|---|---|
| 1 | 8 | 7.1 | 7.6 | 62% |
| 2 | 7 | 13.4 | 13.2 | 71% |
| 4 | 5 | 28.3 | 29.8 | 20% |
| 8 | 1 | 40.4 | 51.8 | 0% |

Most recent scored forecasts:

| Issued for week | Weeks ahead | Target week | Forecast | Actual | Error |
|---|---|---|---|---|---|
| 2026-11-07 | 4 | 2026-12-05 | 62 | 31 | +30.6 |
| 2026-11-14 | 1 | 2026-11-21 | 56 | 43 | +13.4 |
| 2026-11-14 | 2 | 2026-11-28 | 57 | 27 | +30.0 |
| 2026-11-14 | 4 | 2026-12-12 | 56 | 21 | +34.8 |
| 2026-11-21 | 1 | 2026-11-28 | 42 | 27 | +15.4 |
| 2026-11-21 | 2 | 2026-12-05 | 43 | 31 | +12.3 |
| 2026-11-21 | 4 | 2026-12-19 | 44 | 15 | +29.3 |
| 2026-11-28 | 1 | 2026-12-05 | 30 | 31 | -1.4 |
| 2026-11-28 | 2 | 2026-12-12 | 32 | 21 | +10.3 |
| 2026-12-05 | 1 | 2026-12-12 | 25 | 21 | +3.7 |
| 2026-12-05 | 2 | 2026-12-19 | 27 | 15 | +11.9 |
| 2026-12-12 | 1 | 2026-12-19 | 25 | 15 | +10.3 |
