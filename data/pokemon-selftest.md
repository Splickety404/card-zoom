## Picture index: pokemon

20724 artworks, 1.5 MB. Chosen colour weight 1.5, max distance 38.3.

### Top-1 accuracy on degraded cards (by card height in px)

| height | n | w=0.25 | w=0.5 | w=1 | w=1.5 | w=2 | w=3 | dist p50 / p95 (hits, chosen w) | margin p10 |
|---|---|---|---|---|---|---|---|---|---|
| 32 | 798 | 91.0% | 98.2% | 99.5% | 99.5% | 99.6% | 99.1% | 32.0 / 42.4 | 9.9 |
| 48 | 798 | 95.2% | 99.2% | 99.9% | 100.0% | 100.0% | 99.9% | 29.8 / 38.9 | 12.3 |
| 72 | 798 | 97.0% | 99.6% | 99.9% | 100.0% | 100.0% | 100.0% | 28.6 / 37.2 | 14.0 |
| 120 | 798 | 99.6% | 100.0% | 100.0% | 100.0% | 99.9% | 99.9% | 25.6 / 34.1 | 16.7 |

Non-card crops, best distance (chosen w): p05 41.1, p50 56.0, p90 63.3

### Learned embedding

Top-1 by card height: 32px 92.9%, 48px 99.1%, 72px 100.0%, 120px 100.0%.
Correct matches' similarity p05 0.731, p50 0.848; lead p10 0.102. Non-cards' best similarity p50 0.508, p99 0.696.
Accepted (similarity ≥ 0.696, lead ≥ 0.02) and correct: 32px 54.0%, 48px 94.5%, 72px 99.5%, 120px 100.0%

Share of cards identified correctly *and* under the cut-off: 32px 84.8%, 48px 93.7%, 72px 96.1%, 120px 98.5%
