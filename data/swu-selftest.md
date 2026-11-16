## Picture index: swu

6238 artworks, 0.5 MB. Chosen colour weight 3, max distance 61.1.

### Top-1 accuracy on degraded cards (by card height in px)

| height | n | w=0.25 | w=0.5 | w=1 | w=1.5 | w=2 | w=3 | dist p50 / p95 (hits, chosen w) | margin p10 |
|---|---|---|---|---|---|---|---|---|---|
| 32 | 656 | 83.7% | 88.1% | 91.8% | 93.8% | 94.7% | 95.1% | 45.1 / 63.8 | 7.4 |
| 48 | 656 | 86.0% | 89.8% | 93.4% | 93.9% | 94.5% | 95.0% | 43.0 / 61.7 | 8.4 |
| 72 | 656 | 85.5% | 90.1% | 92.2% | 93.0% | 94.1% | 94.7% | 42.3 / 60.3 | 9.1 |
| 120 | 656 | 90.7% | 93.4% | 95.1% | 96.8% | 97.1% | 97.3% | 36.6 / 53.2 | 9.0 |

Non-card crops, best distance (chosen w): p05 71.7, p50 93.8, p90 106.2

### Learned embedding

Top-1 by card height: 32px 96.6%, 48px 100.0%, 72px 100.0%, 120px 100.0%.
Correct matches' similarity p05 0.736, p50 0.866; lead p10 0.136. Non-cards' best similarity p50 0.498, p99 0.689.
Accepted (similarity ≥ 0.689, lead ≥ 0.02) and correct: 32px 59.9%, 48px 96.8%, 72px 99.8%, 120px 100.0%

Share of cards identified correctly *and* under the cut-off: 32px 87.3%, 48px 89.3%, 72px 90.7%, 120px 96.3%
