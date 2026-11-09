## Picture index: mtg

69131 artworks, 5.1 MB. Chosen colour weight 3, max distance 55.3.

### Top-1 accuracy on degraded cards (by card height in px)

| height | n | w=0.25 | w=0.5 | w=1 | w=1.5 | w=2 | w=3 | dist p50 / p95 (hits, chosen w) | margin p10 |
|---|---|---|---|---|---|---|---|---|---|
| 32 | 800 | 78.1% | 89.3% | 95.0% | 97.0% | 97.3% | 97.5% | 46.0 / 61.5 | 10.3 |
| 48 | 800 | 86.9% | 94.9% | 98.0% | 98.5% | 98.8% | 98.8% | 40.8 / 57.1 | 14.8 |
| 72 | 800 | 90.3% | 96.4% | 98.4% | 98.8% | 98.9% | 98.9% | 38.1 / 54.0 | 17.9 |
| 120 | 800 | 95.8% | 98.4% | 99.1% | 99.1% | 99.1% | 99.1% | 33.4 / 50.1 | 22.1 |

Non-card crops, best distance (chosen w): p05 60.1, p50 75.5, p90 92.2

### Learned embedding

Top-1 by card height: 32px 93.1%, 48px 99.1%, 72px 99.5%, 120px 99.5%.
Correct matches' similarity p05 0.754, p50 0.866; lead p10 0.13. Non-cards' best similarity p50 0.548, p99 0.803.
Accepted (similarity ≥ 0.803, lead ≥ 0.02) and correct: 32px 12.0%, 48px 70.4%, 72px 97.5%, 120px 99.1%

Share of cards identified correctly *and* under the cut-off: 32px 84.1%, 48px 92.8%, 72px 94.9%, 120px 97.3%
