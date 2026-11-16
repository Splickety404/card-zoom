## Picture index: mtg

69186 artworks, 5.1 MB. Chosen colour weight 1.5, max distance 35.7.

### Top-1 accuracy on degraded cards (by card height in px)

| height | n | w=0.25 | w=0.5 | w=1 | w=1.5 | w=2 | w=3 | dist p50 / p95 (hits, chosen w) | margin p10 |
|---|---|---|---|---|---|---|---|---|---|
| 32 | 800 | 79.1% | 90.0% | 96.4% | 97.1% | 97.0% | 97.0% | 30.7 / 39.5 | 6.9 |
| 48 | 800 | 88.0% | 95.6% | 98.0% | 98.4% | 98.1% | 98.0% | 27.5 / 36.6 | 9.9 |
| 72 | 800 | 92.0% | 97.3% | 98.6% | 98.6% | 98.8% | 98.5% | 25.3 / 34.8 | 11.9 |
| 120 | 800 | 97.6% | 98.9% | 99.1% | 99.4% | 99.4% | 99.4% | 22.3 / 32.2 | 14.3 |

Non-card crops, best distance (chosen w): p05 39.4, p50 48.5, p90 57.5

### Learned embedding

Top-1 by card height: 32px 93.5%, 48px 99.5%, 72px 99.8%, 120px 99.6%.
Correct matches' similarity p05 0.756, p50 0.867; lead p10 0.133. Non-cards' best similarity p50 0.553, p99 0.81.
Accepted (similarity ≥ 0.81, lead ≥ 0.02) and correct: 32px 8.6%, 48px 68.6%, 72px 96.4%, 120px 99.3%

Share of cards identified correctly *and* under the cut-off: 32px 78.3%, 48px 91.5%, 72px 95.4%, 120px 98.0%
