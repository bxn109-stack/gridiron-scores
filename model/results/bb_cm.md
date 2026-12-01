# Basketball Claude Model

Updated 2026-12-01T02:38Z. Claude's own algorithm from box-score data only (possessions, efficiency, pace, four factors, rest). Tuned on early seasons, scored walk-forward on later seasons it never saw. Gated: it is labeled unvalidated and moves no chance until the spread gate passes. Break-even at −110 is 52.4%.

## NBA

Settings `{"k": 0.04, "kp": 0.03, "regress": 0.7, "hca": 3.0, "b2b": -2.65}`; 5587 of 5587 games had box totals.
- Test seasons 2025–2026: 49.44% against the closing spread (1066 games), 67.23% winners, 51.22% on totals (1066); margin miss 11.25 vs the close's 11.2
- Gate: **FAIL** (no reliable gain over the closing line (log-loss gain -0.0003, t = -0.29)); games with a closing line: 2669
- 30 teams rated this season; players with box scores: 407

## MBB

Settings `{"k": 0.11, "kp": 0.03, "regress": 0.85, "hca": 3.0, "b2b": -1.36}`; 26676 of 26693 games had box totals.
- Test seasons 2025–2026: 50.63% against the closing spread (4766 games), 71.88% winners, 49.5% on totals (4790); margin miss 9.34 vs the close's 8.86
- Gate: **FAIL** (not enough games with a closing line); games with a closing line: 11740
- 625 teams rated this season; players with box scores: 6513

## WBB

Settings `{"k": 0.11, "kp": 0.06, "regress": 0.85, "hca": 3.0, "b2b": 0.0}`; 25305 of 25331 games had box totals.
- Test seasons 2025–2026: 50.8% against the closing spread (811 games), 76.75% winners, 47.61% on totals (796); margin miss 9.81 vs the close's 9.82
- Gate: **FAIL** (not enough games with a closing line); games with a closing line: 962
- 594 teams rated this season; players with box scores: 5968

## WNBA

Settings `{"k": 0.07, "kp": 0.06, "regress": 0.5, "hca": 2.0, "b2b": 0.0}`; 1193 of 1193 games had box totals.
- Test seasons 2025–2026: 54.96% against the closing spread (353 games), 66.17% winners, 49.86% on totals (353); margin miss 10.38 vs the close's 9.83
- Gate: **FAIL** (not enough games with a closing line); games with a closing line: 354
- 17 teams rated this season; players with box scores: 236

