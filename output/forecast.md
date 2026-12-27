# Outlook from the week ending 2026-12-26

Current reading: **19 (Low)**. The table shows where a small statistical model expects the headline to be, with ranges taken from the model's own historical errors. Treat it as tendency, not prediction: at these horizons the model beats "no change" only modestly (see the track record below), and scheduled catalysts in `lookahead.md` can override any of it.

| Weeks ahead | Week ending | Expected | 50% range | 80% range | Chance up 5+ | Chance down 5+ | Chance High or Severe | Chance below 50 |
|---|---|---|---|---|---|---|---|---|
| 1 | 2027-01-02 | 21 (Moderate) | 17–24 | 12–31 | 25% | 16% | 0% | 99% |
| 2 | 2027-01-09 | 23 (Moderate) | 16–29 | 9–38 | 43% | 20% | 0% | 96% |
| 4 | 2027-01-23 | 26 (Moderate) | 16–35 | 6–48 | 55% | 22% | 0% | 93% |
| 8 | 2027-02-20 | 30 (Moderate) | 17–46 | 0–58 | 64% | 22% | 1% | 81% |

## Why (four-week horizon)

Expected change in points, by what is driving it:

- Where the reading sits relative to normal, and its recent momentum: **+4.3**
- How much of it is shock-driven (safety, geopolitics, disasters), which fades faster: **+2.2**
- How much of it is background pressure (cost of living, jobs, politics), which persists: **+0.1**

Largest single factors: the headline level (+1.9); public safety and unrest reading (+1.8); the quarter's move (+1.5); political and institutional reading (+1.2).

## What has usually happened from here

Weeks since 2010 that showed the same band, and where the headline was afterwards:

| Band now | Weeks ahead | Weeks | Average then | Average later | Higher by 5+ | Lower by 5+ | High or Severe later | Below 50 later |
|---|---|---|---|---|---|---|---|---|
| **Low** | 2 | 142 | 9.9 | 17.1 | 36% | 13% | 1% | 93% |
| Moderate | 2 | 262 | 35.8 | 37.3 | 37% | 37% | 1% | 78% |
| Elevated | 2 | 298 | 64.7 | 60.7 | 22% | 42% | 8% | 23% |
| High | 2 | 145 | 87.7 | 85.9 | 11% | 29% | 82% | 0% |
| Severe | 2 | 38 | 97.7 | 96.1 | 0% | 11% | 100% | 0% |
| **Low** | 4 | 142 | 9.9 | 21.7 | 51% | 11% | 0% | 88% |
| Moderate | 4 | 260 | 35.9 | 39.3 | 45% | 36% | 2% | 68% |
| Elevated | 4 | 298 | 64.7 | 58.1 | 26% | 49% | 14% | 34% |
| High | 4 | 145 | 87.7 | 83.5 | 17% | 43% | 70% | 1% |
| Severe | 4 | 38 | 97.7 | 93.5 | 0% | 29% | 95% | 0% |
| **Low** | 8 | 142 | 9.9 | 31.1 | 67% | 11% | 0% | 75% |
| Moderate | 8 | 258 | 35.9 | 41.0 | 53% | 35% | 4% | 59% |
| Elevated | 8 | 296 | 64.7 | 55.3 | 31% | 55% | 20% | 43% |
| High | 8 | 145 | 87.7 | 77.2 | 21% | 55% | 56% | 11% |
| Severe | 8 | 38 | 97.7 | 91.2 | 0% | 53% | 92% | 0% |

## Track record (yearly-refit backtest, no look-ahead)

Mean absolute error in percentile points, 2010 onward. "Persistence" is the forecast that nothing changes.

| Weeks ahead | Weeks tested | Persistence error | Model error | Improvement | Direction right | Direction right when confident | Weeks that rose 5+ | Weeks that fell 5+ |
|---|---|---|---|---|---|---|---|---|
| 1.0 | 886.0 | 6.22 | 6.15 | +1% | 58% | 67% | 19% | 25% |
| 2.0 | 885.0 | 9.44 | 9.24 | +2% | 59% | 70% | 26% | 32% |
| 4.0 | 883.0 | 13.52 | 12.96 | +4% | 65% | 76% | 33% | 37% |
| 8.0 | 879.0 | 19.59 | 17.83 | +9% | 68% | 75% | 40% | 42% |

How to read this: the index is persistent, so the best one- or two-week forecast is close to the current reading. The model's edge grows with the horizon because it knows two things persistence doesn't: readings far above normal ease back, and anxiety driven by shocks fades faster than anxiety driven by background pressure. "Confident" means the quarter of weeks where the model expected the largest moves.

The model is half-weight ridge regression on the current level, recent momentum, and the six dimension readings with their four-week changes; it is refit every year on data up to that year. Forecasts are stored in `ai_index.forecasts` so they can be scored against what actually happened.

## Forecasts issued so far, scored

| Weeks ahead | Forecasts scored | Model error | Persistence error | Inside 80% range |
|---|---|---|---|---|
| 1 | 9 | 5.5 | 6.8 | 78% |
| 2 | 8 | 11.4 | 10.4 | 75% |
| 4 | 6 | 24.3 | 24.0 | 50% |
| 8 | 2 | 34.0 | 41.6 | 0% |

Most recent scored forecasts:

| Issued for week | Weeks ahead | Target week | Forecast | Actual | Error |
|---|---|---|---|---|---|
| 2026-11-14 | 4 | 2026-12-12 | 56 | 22 | +34.2 |
| 2026-11-21 | 1 | 2026-11-28 | 42 | 27 | +14.8 |
| 2026-11-21 | 2 | 2026-12-05 | 43 | 31 | +12.3 |
| 2026-11-21 | 4 | 2026-12-19 | 44 | 25 | +18.6 |
| 2026-11-28 | 1 | 2026-12-05 | 30 | 31 | -1.4 |
| 2026-11-28 | 2 | 2026-12-12 | 32 | 22 | +9.7 |
| 2026-11-28 | 4 | 2026-12-26 | 34 | 19 | +14.4 |
| 2026-12-05 | 1 | 2026-12-12 | 25 | 22 | +3.1 |
| 2026-12-05 | 2 | 2026-12-19 | 27 | 25 | +1.2 |
| 2026-12-12 | 1 | 2026-12-19 | 25 | 25 | -0.4 |
| 2026-12-12 | 2 | 2026-12-26 | 27 | 19 | +7.7 |
| 2026-12-19 | 1 | 2026-12-26 | 17 | 19 | -2.6 |
