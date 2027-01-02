# Outlook from the week ending 2027-01-02

Current reading: **17 (Low)**. The table shows where a small statistical model expects the headline to be, with ranges taken from the model's own historical errors. Treat it as tendency, not prediction: at these horizons the model beats "no change" only modestly (see the track record below), and scheduled catalysts in `lookahead.md` can override any of it.

| Weeks ahead | Week ending | Expected | 50% range | 80% range | Chance up 5+ | Chance down 5+ | Chance High or Severe | Chance below 50 |
|---|---|---|---|---|---|---|---|---|
| 1 | 2027-01-09 | 19 (Low) | 14–22 | 10–29 | 26% | 16% | 0% | 99% |
| 2 | 2027-01-16 | 21 (Moderate) | 14–27 | 6–36 | 42% | 20% | 0% | 97% |
| 4 | 2027-01-30 | 23 (Moderate) | 13–32 | 2–45 | 53% | 23% | 0% | 94% |
| 8 | 2027-02-27 | 28 (Moderate) | 14–44 | 0–56 | 64% | 22% | 1% | 83% |

## Why (four-week horizon)

Expected change in points, by what is driving it:

- Where the reading sits relative to normal, and its recent momentum: **+5.1**
- How much of it is shock-driven (safety, geopolitics, disasters), which fades faster: **+1.6**
- How much of it is background pressure (cost of living, jobs, politics), which persists: **-0.6**

Largest single factors: the quarter's move (+2.1); the headline level (+2.0); public safety and unrest reading (+1.9); the hottest dimension (+1.1).

## What has usually happened from here

Weeks since 2010 that showed the same band, and where the headline was afterwards:

| Band now | Weeks ahead | Weeks | Average then | Average later | Higher by 5+ | Lower by 5+ | High or Severe later | Below 50 later |
|---|---|---|---|---|---|---|---|---|
| **Low** | 2 | 142 | 9.9 | 17.1 | 36% | 13% | 1% | 93% |
| Moderate | 2 | 263 | 35.8 | 37.1 | 37% | 37% | 0% | 78% |
| Elevated | 2 | 297 | 64.6 | 60.8 | 23% | 42% | 8% | 23% |
| High | 2 | 146 | 87.6 | 85.8 | 11% | 29% | 82% | 0% |
| Severe | 2 | 38 | 97.7 | 96.1 | 0% | 11% | 100% | 0% |
| **Low** | 4 | 142 | 9.9 | 21.7 | 51% | 11% | 0% | 88% |
| Moderate | 4 | 261 | 35.9 | 39.1 | 43% | 36% | 2% | 68% |
| Elevated | 4 | 297 | 64.6 | 58.2 | 26% | 48% | 14% | 34% |
| High | 4 | 146 | 87.6 | 83.3 | 16% | 43% | 69% | 1% |
| Severe | 4 | 38 | 97.7 | 93.5 | 0% | 29% | 95% | 0% |
| **Low** | 8 | 142 | 9.9 | 31.1 | 67% | 11% | 0% | 75% |
| Moderate | 8 | 258 | 35.9 | 41.0 | 54% | 34% | 4% | 59% |
| Elevated | 8 | 296 | 64.6 | 55.2 | 30% | 54% | 20% | 44% |
| High | 8 | 146 | 87.6 | 77.0 | 21% | 55% | 55% | 12% |
| Severe | 8 | 38 | 97.7 | 91.2 | 0% | 53% | 92% | 0% |

## Track record (yearly-refit backtest, no look-ahead)

Mean absolute error in percentile points, 2010 onward. "Persistence" is the forecast that nothing changes.

| Weeks ahead | Weeks tested | Persistence error | Model error | Improvement | Direction right | Direction right when confident | Weeks that rose 5+ | Weeks that fell 5+ |
|---|---|---|---|---|---|---|---|---|
| 1.0 | 887.0 | 6.21 | 6.14 | +1% | 58% | 66% | 19% | 25% |
| 2.0 | 886.0 | 9.48 | 9.28 | +2% | 60% | 71% | 26% | 33% |
| 4.0 | 884.0 | 13.55 | 13.01 | +4% | 65% | 75% | 33% | 37% |
| 8.0 | 880.0 | 19.64 | 17.89 | +9% | 67% | 75% | 40% | 42% |

How to read this: the index is persistent, so the best one- or two-week forecast is close to the current reading. The model's edge grows with the horizon because it knows two things persistence doesn't: readings far above normal ease back, and anxiety driven by shocks fades faster than anxiety driven by background pressure. "Confident" means the quarter of weeks where the model expected the largest moves.

The model is half-weight ridge regression on the current level, recent momentum, and the six dimension readings with their four-week changes; it is refit every year on data up to that year. Forecasts are stored in `ai_index.forecasts` so they can be scored against what actually happened.

## Forecasts issued so far, scored

| Weeks ahead | Forecasts scored | Model error | Persistence error | Inside 80% range |
|---|---|---|---|---|
| 1 | 10 | 5.4 | 6.5 | 80% |
| 2 | 9 | 10.1 | 10.0 | 78% |
| 4 | 7 | 21.7 | 22.0 | 57% |
| 8 | 3 | 35.6 | 41.0 | 33% |

Most recent scored forecasts:

| Issued for week | Weeks ahead | Target week | Forecast | Actual | Error |
|---|---|---|---|---|---|
| 2026-11-21 | 4 | 2026-12-19 | 44 | 28 | +15.9 |
| 2026-11-28 | 1 | 2026-12-05 | 30 | 31 | -1.4 |
| 2026-11-28 | 2 | 2026-12-12 | 32 | 22 | +9.3 |
| 2026-11-28 | 4 | 2026-12-26 | 34 | 20 | +13.6 |
| 2026-12-05 | 1 | 2026-12-12 | 25 | 22 | +2.7 |
| 2026-12-05 | 2 | 2026-12-19 | 27 | 28 | -1.5 |
| 2026-12-05 | 4 | 2027-01-02 | 28 | 17 | +11.6 |
| 2026-12-12 | 1 | 2026-12-19 | 25 | 28 | -3.1 |
| 2026-12-12 | 2 | 2026-12-26 | 27 | 20 | +6.9 |
| 2026-12-19 | 1 | 2026-12-26 | 17 | 20 | -3.4 |
| 2026-12-19 | 2 | 2027-01-02 | 19 | 17 | +2.1 |
| 2026-12-26 | 1 | 2027-01-02 | 21 | 17 | +3.8 |
