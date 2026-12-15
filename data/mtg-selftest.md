## Picture index: mtg

69361 artworks, 5.1 MB. Chosen colour weight 2, max distance 42.1.

### Top-1 accuracy on degraded cards (by card height in px)

| height | n | w=0.25 | w=0.5 | w=1 | w=1.5 | w=2 | w=3 | dist p50 / p95 (hits, chosen w) | margin p10 |
|---|---|---|---|---|---|---|---|---|---|
| 32 | 800 | 78.5% | 92.0% | 97.1% | 97.5% | 98.0% | 97.9% | 35.5 / 46.5 | 8.8 |
| 48 | 800 | 88.1% | 97.1% | 98.9% | 98.9% | 98.9% | 98.8% | 31.8 / 43.0 | 13.5 |
| 72 | 800 | 92.4% | 97.8% | 99.1% | 99.3% | 99.3% | 99.0% | 29.7 / 40.8 | 15.0 |
| 120 | 800 | 97.9% | 99.0% | 99.1% | 99.1% | 99.3% | 99.1% | 25.5 / 36.5 | 19.2 |

Non-card crops, best distance (chosen w): p05 48.0, p50 58.5, p90 69.6

### Learned embedding

Top-1 by card height: 32px 94.6%, 48px 99.0%, 72px 99.5%, 120px 99.6%.
Correct matches' similarity p05 0.744, p50 0.867; lead p10 0.13. Non-cards' best similarity p50 0.556, p99 0.806.
Accepted (similarity ≥ 0.806, lead ≥ 0.02) and correct: 32px 9.3%, 48px 67.4%, 72px 96.9%, 120px 98.9%

Share of cards identified correctly *and* under the cut-off: 32px 81.8%, 48px 92.6%, 72px 95.8%, 120px 97.4%
