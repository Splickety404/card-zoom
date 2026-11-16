## Picture index: lorcana

3515 artworks, 0.3 MB. Chosen colour weight 1.5, max distance 31.9.

### Top-1 accuracy on degraded cards (by card height in px)

| height | n | w=0.25 | w=0.5 | w=1 | w=1.5 | w=2 | w=3 | dist p50 / p95 (hits, chosen w) | margin p10 |
|---|---|---|---|---|---|---|---|---|---|
| 32 | 799 | 98.1% | 99.7% | 99.9% | 99.9% | 99.9% | 99.7% | 27.8 / 36.4 | 17.7 |
| 48 | 799 | 99.1% | 99.7% | 99.7% | 99.9% | 99.9% | 99.9% | 24.9 / 33.2 | 21.0 |
| 72 | 799 | 99.6% | 99.7% | 99.9% | 99.9% | 99.9% | 99.9% | 22.8 / 30.6 | 23.9 |
| 120 | 799 | 99.7% | 100.0% | 100.0% | 100.0% | 100.0% | 100.0% | 19.5 / 26.8 | 27.5 |

Non-card crops, best distance (chosen w): p05 50.4, p50 59.6, p90 66.0

### Learned embedding

Top-1 by card height: 32px 98.4%, 48px 99.9%, 72px 100.0%, 120px 99.9%.
Correct matches' similarity p05 0.791, p50 0.883; lead p10 0.172. Non-cards' best similarity p50 0.428, p99 0.621.
Accepted (similarity ≥ 0.621, lead ≥ 0.02) and correct: 32px 94.6%, 48px 99.9%, 72px 100.0%, 120px 99.9%

Share of cards identified correctly *and* under the cut-off: 32px 78.0%, 48px 93.0%, 72px 96.9%, 120px 99.6%
