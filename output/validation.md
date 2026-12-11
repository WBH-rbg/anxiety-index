# Validation report

Generated 2026-12-11. Methodology v0.1 prototype.

## 1. Face validity

Does the index read tense when everyone remembers tension, and calm when they remember calm?

| Period | Expected | Mean | Max | Weeks ≥80 | Weeks | Verdict |
|---|---|---|---|---|---|---|
| 9/11 and aftermath | tense | 86.8 | 99.9 | 8 | 11 | pass |
| Iraq invasion | tense | 87.4 | 94.1 | 6 | 7 | pass |
| Mid-2000s calm | calm | 21.7 | 69.0 | 0 | 131 | pass |
| Financial crisis | tense | 86.4 | 99.8 | 20 | 29 | pass |
| Debt-ceiling summer | tense | 70.1 | 83.1 | 1 | 7 | pass |
| 2013-2015 calm | calm | 19.9 | 76.7 | 0 | 156 | pass |
| COVID onset | tense | 81.9 | 88.0 | 6 | 8 | pass |
| Summer 2020 | tense | 98.1 | 100.0 | 7 | 7 | pass |
| Jan 6 week | tense | 86.1 | 90.6 | 2 | 3 | pass |
| Ukraine invasion | tense | 98.4 | 99.1 | 5 | 5 | pass |
| Inflation peak | tense | 97.1 | 99.4 | 6 | 6 | pass |
| Spring 2025 tariffs | tense | 95.6 | 98.3 | 4 | 4 | pass |

## 2. External series

Correlation of the weekly headline with series that should track public anxiety but are not inputs to the headline (detrended with a 52-week rolling median). 'lead+k' means the index this week vs. the series k weeks later.

| Series | Weeks | Level | Detrended | lead−4 | lead−2 | lead−1 | lead+1 | lead+2 | lead+4 |
|---|---|---|---|---|---|---|---|---|---|
| Wikipedia views: Anxiety | 597 | -0.248 | -0.305 | -0.302 | -0.304 | -0.303 | -0.314 | -0.314 | -0.304 |
| Wikipedia views: Anxiety disorder | 597 | -0.367 | -0.275 | -0.233 | -0.26 | -0.266 | -0.275 | -0.268 | -0.241 |
| Wikipedia views: Panic attack | 597 | -0.285 | -0.163 | -0.143 | -0.157 | -0.155 | -0.177 | -0.188 | -0.193 |
| News share: boycotts | 614 | -0.133 | -0.072 | -0.065 | -0.058 | -0.067 | -0.069 | -0.092 | -0.076 |
| Average tone of all US news (sign flipped) | 614 | 0.03 | 0.151 | 0.074 | 0.114 | 0.146 | 0.047 | 0.0 | -0.059 |
| Share of US event coverage: conflict | 1353 | -0.016 | 0.134 | 0.039 | 0.083 | 0.114 | 0.09 | 0.068 | 0.045 |
| Hostile acts toward businesses, share of US event coverage | 1353 | 0.038 | -0.051 | -0.043 | -0.047 | -0.047 | -0.042 | -0.035 | -0.04 |
| Hostile share of business-related coverage | 1353 | -0.08 | 0.016 | 0.009 | 0.018 | 0.021 | 0.002 | 0.01 | 0.006 |

## 3. Corporate backlash events (curated outcome log)

119 dated backlash episodes since 2015-03-17. The reading a planner would have seen the week before an episode averaged **59.2**, against **58.5** for all weeks in the same span.

By severity (1 = brief viral moment, 5 = sustained national controversy):

| Severity | Episodes | Mean reading the week before |
|---|---|---|
| 1 | 2 | 25.7 |
| 2 | 39 | 54.0 |
| 3 | 44 | 66.4 |
| 4 | 23 | 58.6 |
| 5 | 11 | 56.1 |

Episodes in the following two weeks, per 100 weeks, by the band shown that week:

| Band | Weeks | Any episode | Severity ≥3 |
|---|---|---|---|
| Low | 57 | 28.1 | 21.1 |
| Moderate | 173 | 43.9 | 27.7 |
| Elevated | 218 | 41.3 | 33.9 |
| High | 126 | 50.0 | 38.1 |
| Severe | 38 | 42.1 | 34.2 |

Same test split by era (the log is denser after 2023, and those years were tenser, so each era is checked on its own):

| Era | Reading | Weeks | Severity ≥3 episodes in next two weeks, per 100 weeks |
|---|---|---|---|
| 2015-2023 | Low/Moderate | 169 | 20.7 |
| 2015-2023 | Elevated | 153 | 26.8 |
| 2015-2023 | High/Severe | 137 | 39.4 |
| 2024-2026 | Low/Moderate | 61 | 41.0 |
| 2024-2026 | Elevated | 65 | 50.8 |
| 2024-2026 | High/Severe | 27 | 25.9 |

Dimension readings the week before episodes vs. all weeks:

| Dimension | Before episodes | All weeks | Difference |
|---|---|---|---|
| Jobs and financial security | 65.5 | 59.0 | +6.5 |
| Political and institutional | 63.0 | 56.7 | +6.3 |
| Cost of living | 62.2 | 60.3 | +1.9 |
| Disasters, climate and health | 54.4 | 51.8 | +2.6 |
| Geopolitical | 51.3 | 53.9 | -2.6 |
| Public safety and unrest | 47.0 | 46.2 | +0.8 |

Does the hot dimension predict the *kind* of episode? Each trigger type is paired with the dimension it should feed on; the table compares that dimension's reading the week before episodes of that type with its reading before other types and in all weeks, and how often it was the hottest dimension.

| Trigger type | Dimension | Episodes | Dim. before this type | Before other types | All weeks | Hottest dim. before this type | Before other types |
|---|---|---|---|---|---|---|---|
| political_stance | Political and institutional | 35 | 68.1 | 60.8 | 56.7 | 17% | 18% |
| executive_statement | Political and institutional | 11 | 62.8 | 63.0 | 56.7 | 18% | 18% |
| pricing | Cost of living | 9 | 60.5 | 62.4 | 60.3 | 22% | 20% |
| labor_layoffs | Jobs and financial security | 9 | 62.9 | 65.7 | 59.0 | 33% | 25% |
| product_safety | Disasters, climate and health | 13 | 55.0 | 54.4 | 51.8 | 15% | 12% |
| service_incident | Disasters, climate and health | 8 | 39.8 | 55.5 | 51.8 | 0% | 14% |
| data_privacy | Political and institutional | 6 | 60.3 | 63.1 | 56.7 | 17% | 18% |
| marketing_misstep | Public safety and unrest | 16 | 36.0 | 48.7 | 46.2 | 6% | 11% |

Caveats: the log is curated and incomplete, episodes cluster in recent years when the log is richer, and the index was not tuned to this log. A clean result here is encouraging, not proof; a null result means the structure needs work.
