# Outlook from the week ending 2026-12-26

Current reading: **19 (Low)**. The table shows where a small statistical model expects the headline to be, with ranges taken from the model's own historical errors. Treat it as tendency, not prediction: at these horizons the model beats "no change" only modestly (see the track record below), and scheduled catalysts in `lookahead.md` can override any of it.

| Weeks ahead | Week ending | Expected | 50% range | 80% range | Chance up 5+ | Chance down 5+ | Chance High or Severe | Chance below 50 |
|---|---|---|---|---|---|---|---|---|
| 1 | 2027-01-02 | 21 (Moderate) | 17–24 | 12–31 | 25% | 16% | 0% | 99% |
| 2 | 2027-01-09 | 24 (Moderate) | 16–29 | 9–39 | 43% | 20% | 0% | 96% |
| 4 | 2027-01-23 | 26 (Moderate) | 16–36 | 6–48 | 56% | 21% | 0% | 92% |
| 8 | 2027-02-20 | 31 (Moderate) | 17–47 | 0–59 | 65% | 22% | 2% | 80% |

## Why (four-week horizon)

Expected change in points, by what is driving it:

- Where the reading sits relative to normal, and its recent momentum: **+4.2**
- How much of it is shock-driven (safety, geopolitics, disasters), which fades faster: **+2.6**
- How much of it is background pressure (cost of living, jobs, politics), which persists: **+0.2**

Largest single factors: public safety and unrest reading (+2.0); the headline level (+1.9); the quarter's move (+1.5); geopolitical reading (+1.3).

## What has usually happened from here

Weeks since 2010 that showed the same band, and where the headline was afterwards:

| Band now | Weeks ahead | Weeks | Average then | Average later | Higher by 5+ | Lower by 5+ | High or Severe later | Below 50 later |
|---|---|---|---|---|---|---|---|---|
| **Low** | 2 | 141 | 9.8 | 16.7 | 35% | 12% | 1% | 94% |
| Moderate | 2 | 263 | 35.8 | 37.3 | 37% | 35% | 0% | 78% |
| Elevated | 2 | 298 | 64.6 | 60.8 | 21% | 41% | 9% | 23% |
| High | 2 | 145 | 87.7 | 85.9 | 11% | 28% | 82% | 0% |
| Severe | 2 | 38 | 97.7 | 96.1 | 0% | 11% | 100% | 0% |
| **Low** | 4 | 141 | 9.8 | 21.5 | 51% | 11% | 0% | 88% |
| Moderate | 4 | 261 | 35.8 | 39.2 | 44% | 36% | 2% | 68% |
| Elevated | 4 | 298 | 64.6 | 58.2 | 26% | 49% | 14% | 34% |
| High | 4 | 145 | 87.7 | 83.5 | 17% | 43% | 70% | 1% |
| Severe | 4 | 38 | 97.7 | 93.5 | 0% | 29% | 95% | 0% |
| **Low** | 8 | 141 | 9.8 | 30.8 | 67% | 11% | 0% | 76% |
| Moderate | 8 | 259 | 35.9 | 41.1 | 53% | 34% | 4% | 59% |
| Elevated | 8 | 296 | 64.7 | 55.2 | 31% | 55% | 20% | 44% |
| High | 8 | 145 | 87.7 | 77.2 | 21% | 54% | 56% | 11% |
| Severe | 8 | 38 | 97.7 | 91.2 | 0% | 53% | 92% | 0% |

## Track record (yearly-refit backtest, no look-ahead)

Mean absolute error in percentile points, 2010 onward. "Persistence" is the forecast that nothing changes.

| Weeks ahead | Weeks tested | Persistence error | Model error | Improvement | Direction right | Direction right when confident | Weeks that rose 5+ | Weeks that fell 5+ |
|---|---|---|---|---|---|---|---|---|
| 1.0 | 886.0 | 6.22 | 6.15 | +1% | 58% | 67% | 19% | 25% |
| 2.0 | 885.0 | 9.45 | 9.25 | +2% | 60% | 71% | 26% | 32% |
| 4.0 | 883.0 | 13.54 | 12.99 | +4% | 65% | 76% | 33% | 37% |
| 8.0 | 879.0 | 19.6 | 17.85 | +9% | 68% | 74% | 40% | 42% |

How to read this: the index is persistent, so the best one- or two-week forecast is close to the current reading. The model's edge grows with the horizon because it knows two things persistence doesn't: readings far above normal ease back, and anxiety driven by shocks fades faster than anxiety driven by background pressure. "Confident" means the quarter of weeks where the model expected the largest moves.

The model is half-weight ridge regression on the current level, recent momentum, and the six dimension readings with their four-week changes; it is refit every year on data up to that year. Forecasts are stored in `ai_index.forecasts` so they can be scored against what actually happened.

## Forecasts issued so far, scored

| Weeks ahead | Forecasts scored | Model error | Persistence error | Inside 80% range |
|---|---|---|---|---|
| 1 | 9 | 5.4 | 6.6 | 78% |
| 2 | 8 | 11.4 | 10.2 | 75% |
| 4 | 6 | 24.3 | 23.8 | 50% |
| 8 | 2 | 33.8 | 40.8 | 50% |

Most recent scored forecasts:

| Issued for week | Weeks ahead | Target week | Forecast | Actual | Error |
|---|---|---|---|---|---|
| 2026-11-14 | 4 | 2026-12-12 | 56 | 22 | +34.2 |
| 2026-11-21 | 1 | 2026-11-28 | 42 | 28 | +14.4 |
| 2026-11-21 | 2 | 2026-12-05 | 43 | 30 | +12.9 |
| 2026-11-21 | 4 | 2026-12-19 | 44 | 26 | +18.3 |
| 2026-11-28 | 1 | 2026-12-05 | 30 | 30 | -0.8 |
| 2026-11-28 | 2 | 2026-12-12 | 32 | 22 | +9.7 |
| 2026-11-28 | 4 | 2026-12-26 | 34 | 19 | +14.3 |
| 2026-12-05 | 1 | 2026-12-12 | 25 | 22 | +3.1 |
| 2026-12-05 | 2 | 2026-12-19 | 27 | 26 | +0.9 |
| 2026-12-12 | 1 | 2026-12-19 | 25 | 26 | -0.7 |
| 2026-12-12 | 2 | 2026-12-26 | 27 | 19 | +7.6 |
| 2026-12-19 | 1 | 2026-12-26 | 17 | 19 | -2.7 |
