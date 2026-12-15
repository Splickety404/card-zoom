## Picture index: lorcana

3515 artworks, 0.3 MB. Chosen colour weight 1, max distance 26.7.

### Top-1 accuracy on degraded cards (by card height in px)

| height | n | w=0.25 | w=0.5 | w=1 | w=1.5 | w=2 | w=3 | dist p50 / p95 (hits, chosen w) | margin p10 |
|---|---|---|---|---|---|---|---|---|---|
| 32 | 800 | 98.6% | 99.5% | 99.8% | 99.8% | 99.8% | 99.8% | 22.8 / 30.4 | 13.1 |
| 48 | 800 | 99.3% | 99.8% | 99.8% | 99.8% | 99.8% | 99.8% | 20.7 / 27.4 | 15.7 |
| 72 | 800 | 99.3% | 99.8% | 99.8% | 99.8% | 99.8% | 99.8% | 19.0 / 25.6 | 17.5 |
| 120 | 800 | 99.8% | 99.8% | 99.8% | 99.8% | 99.8% | 99.8% | 16.1 / 22.1 | 20.7 |

Non-card crops, best distance (chosen w): p05 41.2, p50 47.7, p90 52.1

### Learned embedding

Top-1 by card height: 32px 98.6%, 48px 100.0%, 72px 99.9%, 120px 99.9%.
Correct matches' similarity p05 0.785, p50 0.885; lead p10 0.171. Non-cards' best similarity p50 0.429, p99 0.72.
Accepted (similarity ≥ 0.72, lead ≥ 0.02) and correct: 32px 67.0%, 48px 98.1%, 72px 99.9%, 120px 99.9%

Share of cards identified correctly *and* under the cut-off: 32px 79.4%, 48px 93.1%, 72px 96.9%, 120px 99.0%
