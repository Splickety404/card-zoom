## Picture index: yugioh

14855 artworks, 1.1 MB. Chosen colour weight 3, max distance 62.1.

### Top-1 accuracy on degraded cards (by card height in px)

| height | n | w=0.25 | w=0.5 | w=1 | w=1.5 | w=2 | w=3 | dist p50 / p95 (hits, chosen w) | margin p10 |
|---|---|---|---|---|---|---|---|---|---|
| 32 | 800 | 99.3% | 99.9% | 99.9% | 99.9% | 99.9% | 99.8% | 38.0 / 53.3 | 20.3 |
| 48 | 800 | 92.4% | 97.9% | 99.3% | 99.4% | 99.4% | 99.6% | 45.4 / 61.7 | 14.5 |
| 72 | 800 | 91.9% | 97.4% | 99.1% | 99.4% | 99.6% | 99.6% | 44.7 / 64.0 | 16.1 |
| 120 | 800 | 98.3% | 99.6% | 99.6% | 99.6% | 99.6% | 99.6% | 38.5 / 55.2 | 21.3 |

Non-card crops, best distance (chosen w): p05 72.2, p50 91.7, p90 111.0

### Learned embedding

Top-1 by card height: 32px 93.0%, 48px 99.6%, 72px 99.9%, 120px 99.9%.
Correct matches' similarity p05 0.757, p50 0.865; lead p10 0.116. Non-cards' best similarity p50 0.418, p99 0.554.
Accepted (similarity ≥ 0.554, lead ≥ 0.02) and correct: 32px 92.3%, 48px 99.6%, 72px 99.9%, 120px 99.9%

Share of cards identified correctly *and* under the cut-off: 32px 99.4%, 48px 95.0%, 72px 94.3%, 120px 97.8%
