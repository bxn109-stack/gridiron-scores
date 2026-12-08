# Basketball Ledger Model

Updated 2026-12-08T02:18Z. The football Ledger Model's engine on basketball: walk-forward points ratings; settings tuned on early seasons, scored on later seasons never seen while tuning, against ESPN's closing lines. Break-even at −110 is 52.4%.

## NBA

Seasons on disk [2023, 2024, 2025, 2026, 2027]; 2713 games with a closing line. Tuned on 2023–2024, tested on 2025–2026. Settings `{"k": 0.03, "kt": 0.04, "regress": 0.8, "hfa": 3.0, "cap": 30}`.
- Average miss on the margin, test seasons: model 11.72 pts vs closing line 11.21 pts (1070 games)
- Spread gate: **FAIL** (no reliable gain over the closing line (log-loss gain -0.0005, t = -0.45))
- Total gate: **FAIL** (the model's edge has the wrong sign)
- Moneyline blend gate: **FAIL** (no reliable gain over the no-vig moneyline (log-loss gain -0.0023, t = -1.41))
- Ratings for 41 teams; push tables: 68 spread rows, 74 total rows

## MBB

Seasons on disk [2023, 2024, 2025, 2026, 2027]; 12053 games with a closing line. Tuned on 2024–2024, tested on 2025–2026. Settings `{"k": 0.11, "kt": 0.06, "regress": 0.95, "hfa": 4.0, "cap": 30}`.
- Average miss on the margin, test seasons: model 9.21 pts vs closing line 8.86 pts (4766 games)
- Spread gate: **FAIL** (not enough games with a closing line)
- Total gate: **FAIL** (not enough games with a closing line)
- Moneyline blend gate: **FAIL** (not enough games with moneylines)
- Ratings for 1069 teams; push tables: 106 spread rows, 109 total rows

## WBB

Seasons on disk [2023, 2024, 2025, 2026, 2027]; 1008 games with a closing line. Tuned on 2024–2024, tested on 2025–2026. Settings `{"k": 0.11, "kt": 0.06, "regress": 0.95, "hfa": 3.25, "cap": 35}`.
- Average miss on the margin, test seasons: model 10.70 pts vs closing line 9.82 pts (811 games)
- Spread gate: **FAIL** (not enough games with a closing line)
- Total gate: **FAIL** (not enough games with a closing line)
- Moneyline blend gate: **FAIL** (not enough games with moneylines)
- Ratings for 944 teams; push tables: 83 spread rows, 65 total rows

## WNBA

Seasons on disk [2023, 2024, 2025, 2026]; 354 games with a closing line. Tuned on 2023–2024, tested on 2025–2026. Settings `{"k": 0.07, "kt": 0.04, "regress": 0.5, "hfa": 1.5, "cap": 30}`.
- Average miss on the margin, test seasons: model 10.11 pts vs closing line 9.82 pts (354 games)
- Spread gate: **FAIL** (not enough games with a closing line)
- Total gate: **FAIL** (not enough games with a closing line)
- Moneyline blend gate: **FAIL** (not enough games with moneylines)
- Ratings for 23 teams; push tables: 34 spread rows, 35 total rows

A failed gate means the page gives this model no weight: it is shown for comparison only.
