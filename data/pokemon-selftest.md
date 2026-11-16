## Picture index: pokemon

20724 artworks, 1.5 MB. Chosen colour weight 2, max distance 47.2.

### Top-1 accuracy on degraded cards (by card height in px)

| height | n | w=0.25 | w=0.5 | w=1 | w=1.5 | w=2 | w=3 | dist p50 / p95 (hits, chosen w) | margin p10 |
|---|---|---|---|---|---|---|---|---|---|
| 32 | 796 | 91.5% | 97.7% | 99.6% | 99.7% | 99.7% | 99.7% | 38.1 / 50.3 | 11.7 |
| 48 | 796 | 95.6% | 99.1% | 99.7% | 99.7% | 99.9% | 99.9% | 35.4 / 48.7 | 15.0 |
| 72 | 796 | 97.0% | 99.7% | 99.9% | 100.0% | 100.0% | 100.0% | 33.7 / 45.3 | 17.9 |
| 120 | 796 | 98.9% | 100.0% | 100.0% | 100.0% | 100.0% | 99.9% | 30.1 / 41.9 | 21.5 |

Non-card crops, best distance (chosen w): p05 47.2, p50 67.2, p90 76.0

### Learned embedding

Top-1 by card height: 32px 90.1%, 48px 99.1%, 72px 99.9%, 120px 100.0%.
Correct matches' similarity p05 0.732, p50 0.849; lead p10 0.107. Non-cards' best similarity p50 0.503, p99 0.647.
Accepted (similarity ≥ 0.647, lead ≥ 0.02) and correct: 32px 72.2%, 48px 97.7%, 72px 99.9%, 120px 99.9%

Share of cards identified correctly *and* under the cut-off: 32px 89.6%, 48px 92.8%, 72px 96.7%, 120px 98.4%
