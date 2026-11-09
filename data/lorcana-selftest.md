## Picture index: lorcana

3515 artworks, 0.3 MB. Chosen colour weight 1, max distance 26.8.

### Top-1 accuracy on degraded cards (by card height in px)

| height | n | w=0.25 | w=0.5 | w=1 | w=1.5 | w=2 | w=3 | dist p50 / p95 (hits, chosen w) | margin p10 |
|---|---|---|---|---|---|---|---|---|---|
| 32 | 799 | 98.0% | 99.6% | 99.7% | 99.7% | 99.7% | 99.7% | 23.0 / 30.1 | 13.3 |
| 48 | 799 | 99.4% | 99.7% | 99.7% | 99.7% | 99.7% | 99.7% | 20.6 / 27.9 | 15.9 |
| 72 | 799 | 99.7% | 99.7% | 99.7% | 99.7% | 99.7% | 99.7% | 19.1 / 25.5 | 17.9 |
| 120 | 799 | 99.7% | 99.7% | 99.7% | 99.7% | 99.7% | 99.7% | 16.1 / 22.0 | 21.5 |

Non-card crops, best distance (chosen w): p05 41.4, p50 47.4, p90 52.2

### Learned embedding

Top-1 by card height: 32px 98.7%, 48px 99.9%, 72px 100.0%, 120px 100.0%.
Correct matches' similarity p05 0.785, p50 0.883; lead p10 0.176. Non-cards' best similarity p50 0.426, p99 0.743.
Accepted (similarity ≥ 0.743, lead ≥ 0.02) and correct: 32px 55.8%, 48px 97.6%, 72px 100.0%, 120px 100.0%

Share of cards identified correctly *and* under the cut-off: 32px 80.6%, 48px 92.5%, 72px 97.1%, 120px 99.6%
