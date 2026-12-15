## Picture index: yugioh

14907 artworks, 1.1 MB. Chosen colour weight 2, max distance 46.3.

### Top-1 accuracy on degraded cards (by card height in px)

| height | n | w=0.25 | w=0.5 | w=1 | w=1.5 | w=2 | w=3 | dist p50 / p95 (hits, chosen w) | margin p10 |
|---|---|---|---|---|---|---|---|---|---|
| 32 | 800 | 98.1% | 99.6% | 100.0% | 100.0% | 100.0% | 99.9% | 29.1 / 38.8 | 15.8 |
| 48 | 800 | 91.0% | 97.5% | 98.6% | 99.0% | 99.1% | 98.9% | 35.5 / 46.5 | 10.4 |
| 72 | 800 | 92.1% | 97.8% | 98.5% | 98.9% | 99.0% | 99.0% | 34.9 / 46.3 | 11.8 |
| 120 | 800 | 98.5% | 99.4% | 99.5% | 99.5% | 99.6% | 99.5% | 29.3 / 41.4 | 16.7 |

Non-card crops, best distance (chosen w): p05 56.8, p50 71.0, p90 82.4

### Learned embedding

Top-1 by card height: 32px 93.0%, 48px 99.3%, 72px 100.0%, 120px 99.9%.
Correct matches' similarity p05 0.75, p50 0.865; lead p10 0.109. Non-cards' best similarity p50 0.417, p99 0.56.
Accepted (similarity ≥ 0.56, lead ≥ 0.02) and correct: 32px 92.8%, 48px 99.3%, 72px 100.0%, 120px 99.9%

Share of cards identified correctly *and* under the cut-off: 32px 99.4%, 48px 94.1%, 72px 94.1%, 120px 97.8%
