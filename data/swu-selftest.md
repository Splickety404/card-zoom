## Picture index: swu

6238 artworks, 0.5 MB. Chosen colour weight 3, max distance 61.5.

### Top-1 accuracy on degraded cards (by card height in px)

| height | n | w=0.25 | w=0.5 | w=1 | w=1.5 | w=2 | w=3 | dist p50 / p95 (hits, chosen w) | margin p10 |
|---|---|---|---|---|---|---|---|---|---|
| 32 | 662 | 85.5% | 91.2% | 93.5% | 95.5% | 96.1% | 96.4% | 44.4 / 64.1 | 8.3 |
| 48 | 662 | 83.4% | 90.8% | 94.0% | 95.5% | 95.6% | 95.6% | 43.0 / 62.0 | 9.5 |
| 72 | 662 | 86.3% | 91.2% | 94.7% | 95.6% | 95.9% | 96.5% | 41.6 / 60.8 | 8.1 |
| 120 | 662 | 91.8% | 94.6% | 97.4% | 97.7% | 98.2% | 98.3% | 36.7 / 53.8 | 9.0 |

Non-card crops, best distance (chosen w): p05 72.7, p50 93.4, p90 104.7

### Learned embedding

Top-1 by card height: 32px 97.0%, 48px 100.0%, 72px 100.0%, 120px 100.0%.
Correct matches' similarity p05 0.743, p50 0.868; lead p10 0.138. Non-cards' best similarity p50 0.496, p99 0.665.
Accepted (similarity ≥ 0.665, lead ≥ 0.02) and correct: 32px 70.8%, 48px 98.5%, 72px 99.8%, 120px 100.0%

Share of cards identified correctly *and* under the cut-off: 32px 88.4%, 48px 90.6%, 72px 92.3%, 120px 97.3%
