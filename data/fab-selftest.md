## Picture index: fab

16683 artworks, 1.2 MB. Chosen colour weight 1.5, max distance 40.7.

### Top-1 accuracy on degraded cards (by card height in px)

| height | n | w=0.25 | w=0.5 | w=1 | w=1.5 | w=2 | w=3 | dist p50 / p95 (hits, chosen w) | margin p10 |
|---|---|---|---|---|---|---|---|---|---|
| 32 | 800 | 58.8% | 62.6% | 65.0% | 65.1% | 64.9% | 64.3% | 34.4 / 44.6 | 0.0 |
| 48 | 800 | 61.5% | 63.9% | 64.9% | 65.0% | 65.0% | 65.4% | 31.9 / 41.3 | 0.0 |
| 72 | 800 | 60.6% | 63.5% | 64.8% | 65.1% | 65.0% | 65.0% | 31.2 / 40.0 | 0.1 |
| 120 | 800 | 65.0% | 65.9% | 66.0% | 66.1% | 66.3% | 66.4% | 26.8 / 35.2 | 0.1 |

Non-card crops, best distance (chosen w): p05 48.8, p50 56.8, p90 64.4

### Learned embedding

Top-1 by card height: 32px 59.6%, 48px 64.5%, 72px 65.5%, 120px 67.5%.
Correct matches' similarity p05 0.702, p50 0.837; lead p10 0.002. Non-cards' best similarity p50 0.456, p99 0.648.
Accepted (similarity ≥ 0.648, lead ≥ 0.02) and correct: 32px 40.4%, 48px 62.9%, 72px 65.5%, 120px 67.5%

Share of cards identified correctly *and* under the cut-off: 32px 56.3%, 48px 61.1%, 72px 62.4%, 120px 65.6%
