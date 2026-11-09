## Picture index: pokemon

20724 artworks, 1.5 MB. Chosen colour weight 2, max distance 47.1.

### Top-1 accuracy on degraded cards (by card height in px)

| height | n | w=0.25 | w=0.5 | w=1 | w=1.5 | w=2 | w=3 | dist p50 / p95 (hits, chosen w) | margin p10 |
|---|---|---|---|---|---|---|---|---|---|
| 32 | 798 | 91.4% | 97.0% | 99.0% | 99.1% | 99.2% | 99.1% | 37.9 / 51.5 | 11.8 |
| 48 | 798 | 94.4% | 98.9% | 99.7% | 99.7% | 99.7% | 99.7% | 35.5 / 48.4 | 15.2 |
| 72 | 798 | 96.5% | 99.4% | 99.9% | 99.9% | 99.9% | 99.9% | 34.1 / 46.0 | 16.9 |
| 120 | 798 | 98.5% | 99.7% | 99.9% | 99.9% | 99.9% | 99.9% | 30.1 / 41.5 | 19.9 |

Non-card crops, best distance (chosen w): p05 49.7, p50 67.8, p90 77.8

### Learned embedding

Top-1 by card height: 32px 91.5%, 48px 99.4%, 72px 100.0%, 120px 100.0%.
Correct matches' similarity p05 0.733, p50 0.852; lead p10 0.108. Non-cards' best similarity p50 0.492, p99 0.649.
Accepted (similarity ≥ 0.649, lead ≥ 0.02) and correct: 32px 74.8%, 48px 97.6%, 72px 100.0%, 120px 100.0%

Share of cards identified correctly *and* under the cut-off: 32px 88.0%, 48px 93.6%, 72px 96.1%, 120px 98.6%
