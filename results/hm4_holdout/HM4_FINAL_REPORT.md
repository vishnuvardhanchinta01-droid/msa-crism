# Final Locked HM4 Evaluation

## Protocol

- Three sealed HM4 scenes: 21, 65, 69
- HM4 rows: 18,531
- Split SHA-256: `0a75816acad590072e4928d1ed14040e7b5ec63e41d52ecfdeaf8462ba7070cd`
- Aggregation: equal-weight average of member softmax probabilities
- HM4-based selection or tuning: none

## Primary results

| model | ensemble_members | accuracy | macro_f1_scorable | weighted_f1 | nll | ece_10bin |
| --- | --- | --- | --- | --- | --- | --- |
| MLP control | 5 | 0.8524 | 0.7595 | 0.8650 | 0.3659 | 0.0145 |
| Random supervised transformer | 5 | 0.8440 | 0.7599 | 0.8560 | 0.3487 | 0.0239 |
| MAE without teacher | 15 | 0.8520 | 0.7456 | 0.8612 | 0.3474 | 0.0130 |
| Teacher-guided MSA | 15 | 0.8486 | 0.7414 | 0.8582 | 0.3471 | 0.0126 |

## Hypothesis decision

**HM4_SUPERIORITY_NOT_SUPPORTED**

Teacher-guided MSA does not improve the matched no-teacher MAE on both F1 metrics, so final-performance superiority is not supported on HM4.

- Teacher-guided MSA minus matched no-teacher MAE macro-F1: -0.0041
- Teacher-guided MSA minus matched no-teacher MAE weighted-F1: -0.0030
- Teacher-guided MSA exceeds MLP on both F1 metrics: False
- Teacher-guided MSA exceeds random transformer on both F1 metrics: False

## Evidence retained from development experiments

- Masked pretraining improved frozen-probe macro-F1 in all five development folds.
- Teacher guidance improved the matched MAE transfer model during development.
- The fixed 25-token representation remained the strongest tested absolute tokenizer.
- Class-aware and fusion variants did not produce a stable development advantage and were excluded before HM4.

## Scope

The conclusion applies to these three sealed HM4 scenes and this fixed per-pixel CRISM protocol. Use the per-scene and per-class files to describe where gains or failures occur. Do not tune further on HM4.
