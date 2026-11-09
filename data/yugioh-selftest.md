## Picture index: yugioh

14828 artworks, 1.1 MB. Chosen colour weight 2, max distance 46.9.

### Top-1 accuracy on degraded cards (by card height in px)

| height | n | w=0.25 | w=0.5 | w=1 | w=1.5 | w=2 | w=3 | dist p50 / p95 (hits, chosen w) | margin p10 |
|---|---|---|---|---|---|---|---|---|---|
| 32 | 800 | 97.9% | 99.3% | 99.5% | 99.5% | 99.5% | 99.4% | 29.2 / 39.2 | 16.2 |
| 48 | 800 | 91.1% | 97.1% | 99.0% | 99.4% | 99.6% | 99.4% | 35.6 / 47.2 | 11.4 |
| 72 | 800 | 91.4% | 97.1% | 98.9% | 98.8% | 98.8% | 98.6% | 35.0 / 46.9 | 11.7 |
| 120 | 800 | 98.1% | 99.8% | 99.8% | 99.8% | 99.6% | 99.6% | 29.4 / 41.2 | 16.7 |

Non-card crops, best distance (chosen w): p05 58.0, p50 70.2, p90 83.3

### Learned embedding

Top-1 by card height: 32px 92.8%, 48px 99.8%, 72px 100.0%, 120px 100.0%.
Correct matches' similarity p05 0.751, p50 0.867; lead p10 0.122. Non-cards' best similarity p50 0.421, p99 0.544.
Accepted (similarity ≥ 0.544, lead ≥ 0.02) and correct: 32px 92.5%, 48px 99.8%, 72px 100.0%, 120px 100.0%

Share of cards identified correctly *and* under the cut-off: 32px 99.0%, 48px 94.6%, 72px 93.8%, 120px 98.1%
