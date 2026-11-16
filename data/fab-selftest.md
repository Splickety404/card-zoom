## Picture index: fab

16683 artworks, 1.2 MB. Chosen colour weight 1.5, max distance 40.5.

### Top-1 accuracy on degraded cards (by card height in px)

| height | n | w=0.25 | w=0.5 | w=1 | w=1.5 | w=2 | w=3 | dist p50 / p95 (hits, chosen w) | margin p10 |
|---|---|---|---|---|---|---|---|---|---|
| 32 | 799 | 55.9% | 59.8% | 63.5% | 64.1% | 63.8% | 63.1% | 34.7 / 43.9 | 0.1 |
| 48 | 799 | 59.9% | 63.1% | 64.2% | 64.6% | 64.7% | 64.5% | 31.9 / 40.9 | 0.0 |
| 72 | 799 | 61.2% | 64.5% | 65.2% | 65.2% | 65.0% | 64.6% | 31.2 / 40.1 | 0.1 |
| 120 | 799 | 63.5% | 63.7% | 64.2% | 64.5% | 64.3% | 64.2% | 26.7 / 35.0 | 0.1 |

Non-card crops, best distance (chosen w): p05 48.5, p50 55.9, p90 62.8

### Learned embedding

Top-1 by card height: 32px 58.2%, 48px 64.8%, 72px 64.8%, 120px 66.1%.
Correct matches' similarity p05 0.709, p50 0.84; lead p10 0.002. Non-cards' best similarity p50 0.446, p99 0.652.
Accepted (similarity ≥ 0.652, lead ≥ 0.02) and correct: 32px 38.5%, 48px 63.5%, 72px 64.8%, 120px 66.1%

Share of cards identified correctly *and* under the cut-off: 32px 55.7%, 48px 61.1%, 72px 62.3%, 120px 64.1%
