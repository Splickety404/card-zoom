## Picture index: swu

6238 artworks, 0.5 MB. Chosen colour weight 3, max distance 61.6.

### Top-1 accuracy on degraded cards (by card height in px)

| height | n | w=0.25 | w=0.5 | w=1 | w=1.5 | w=2 | w=3 | dist p50 / p95 (hits, chosen w) | margin p10 |
|---|---|---|---|---|---|---|---|---|---|
| 32 | 678 | 85.0% | 89.7% | 92.8% | 94.5% | 95.3% | 96.6% | 45.5 / 64.4 | 6.8 |
| 48 | 678 | 84.8% | 88.9% | 93.4% | 95.0% | 95.3% | 96.0% | 43.5 / 62.7 | 7.4 |
| 72 | 678 | 85.5% | 90.6% | 92.8% | 94.1% | 94.7% | 95.0% | 41.9 / 59.6 | 8.1 |
| 120 | 678 | 90.9% | 93.8% | 95.6% | 96.0% | 96.5% | 96.5% | 36.6 / 53.6 | 12.5 |

Non-card crops, best distance (chosen w): p05 72.5, p50 93.9, p90 106.4

### Learned embedding

Top-1 by card height: 32px 95.3%, 48px 99.3%, 72px 100.0%, 120px 100.0%.
Correct matches' similarity p05 0.741, p50 0.865; lead p10 0.13. Non-cards' best similarity p50 0.501, p99 0.682.
Accepted (similarity ≥ 0.682, lead ≥ 0.02) and correct: 32px 62.5%, 48px 97.2%, 72px 99.9%, 120px 100.0%

Share of cards identified correctly *and* under the cut-off: 32px 89.7%, 48px 90.1%, 72px 91.3%, 120px 95.4%
