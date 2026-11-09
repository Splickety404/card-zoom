## Picture index: fab

16684 artworks, 1.2 MB. Chosen colour weight 1.5, max distance 40.7.

### Top-1 accuracy on degraded cards (by card height in px)

| height | n | w=0.25 | w=0.5 | w=1 | w=1.5 | w=2 | w=3 | dist p50 / p95 (hits, chosen w) | margin p10 |
|---|---|---|---|---|---|---|---|---|---|
| 32 | 800 | 57.9% | 62.4% | 64.1% | 64.6% | 64.9% | 64.9% | 33.8 / 43.9 | 0.0 |
| 48 | 800 | 59.6% | 63.1% | 64.6% | 64.5% | 64.4% | 64.3% | 32.0 / 40.9 | 0.0 |
| 72 | 800 | 60.4% | 63.4% | 64.9% | 65.1% | 65.0% | 64.9% | 30.9 / 40.3 | 0.1 |
| 120 | 800 | 65.3% | 65.6% | 65.6% | 65.8% | 65.5% | 65.5% | 26.5 / 35.1 | 0.1 |

Non-card crops, best distance (chosen w): p05 48.4, p50 56.1, p90 63.7

### Learned embedding

Top-1 by card height: 32px 60.9%, 48px 64.9%, 72px 66.3%, 120px 66.1%.
Correct matches' similarity p05 0.715, p50 0.839; lead p10 0.002. Non-cards' best similarity p50 0.448, p99 0.635.
Accepted (similarity ≥ 0.635, lead ≥ 0.02) and correct: 32px 42.1%, 48px 63.9%, 72px 66.1%, 120px 66.1%

Share of cards identified correctly *and* under the cut-off: 32px 56.3%, 48px 61.0%, 72px 62.3%, 120px 65.8%
