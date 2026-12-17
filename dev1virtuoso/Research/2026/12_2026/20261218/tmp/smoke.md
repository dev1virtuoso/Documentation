# Evaluation report

Split: `test`  
Items: 7

## Provenance

- encoder: `hash`
- pooled layers: [0], feature dimension 128
- probe parameters: 80,189
- lexicon checksum: `6666a4591a97d035`
- corpus: 28 claims over 4 worlds

## Probe metrics

| task | metric | value | baseline |
| --- | --- | --- | --- |
| type | accuracy | 0.4474 | majority 0.4474 |
| type | macro-F1 | 0.103 | random 0.1667 |
| type | ECE | 0.014 | - |
| denotation | top-1 | 0.3 | chance 0.219 |
| denotation | MRR | 0.5433 | - |
| verity | accuracy | 0.3333 | random 0.3333 |
| verity | AUROC true/false | 0.5 | - |
| verity | ECE | 0.381 | - |

Total probe parameters: **80,189**

## Grounding decisions

| configuration | status acc. | coverage | precision on decided | detection AUROC |
| --- | --- | --- | --- | --- |
| symbolic + probes | 1.0 | 0.5714 | 1.0 | 1.0 |
| symbolic only | 1.0 | 0.5714 | 1.0 | 1.0 |
| probe only | 0.2857 | 1.0 | 0.2857 | 0.3 |
| no type-based selection | 1.0 | 0.5714 | 1.0 | 1.0 |
| strict (abstain on disagreement) | 0.7143 | 0.2857 | 1.0 | 1.0 |

### Confusion matrix (gold rows, predicted columns)

| gold \ predicted | supported | contradicted | unverifiable |
| --- | --- | --- | --- |
| supported | 2 | 0 | 0 |
| contradicted | 0 | 2 | 0 |
| unverifiable | 0 | 0 | 3 |
