# Day 16 - Track 4 lab report

**Student ID:** 2A202603881 | **Seed:** 1785081789

## Result

Submission validation accuracy: **92.04%**. 19 runs are recorded in runs.csv, including final; the three seed-lottery runs are not logged. Generated 12,630 test predictions. The test set has no labels, so test accuracy is unknown.

## Why the baseline struggled

A reached 53.0% train and 46.23% validation; step-zero loss 3.77 is close to ln(43)=3.76. On 16 examples, A loss fell from 3.7416 to 1.7415; normalized input fell from 3.7084 to 0.0162. HOG and color features have different scales. Normalization raised B to 89.30%; momentum raised C to 91.27%. The initial loss rules out an obvious label/loss problem, while normalized small-batch overfit shows the code can learn; evidence points to input scale and optimization.

## Experiments

Each run changes one parameter relative to the reference shown. Values are from runs.csv.

| Tag | Ref | Change | Guess | Val | Pattern | Reading |
|---|---|---|---:|---:|---|---|
| A | Start | baseline | 65.0% | 46.23% | underfit | Train and val both low. |
| B | A | normalize on | 88.0% | 89.30% | val <90 | Normalization helps but misses gate. |
| C | B | momentum 0->0.9 | 91.0% | 91.27% | stable, >90 | Momentum raises val to 91.27%. |
| D | C | lr 0.01->0.03 | 92.0% | 91.73% | stable | Moderate lr increase; no divergence. |
| E | C | SGD->Adam | 90.0% | 86.72% | overfit | Train high, val lower. |
| F | C | batch 128->512 | 91.0% | 91.03% | stable | Large batch still learns. |
| F-lr | F | lr 0.01->0.003 | 92.0% | 86.98% | stable; lower val | Lower lr hurts this setting. |
| G | C | hidden (128,)->(256,128) | 91.0% | 90.96% | stable | Larger architecture does not beat C. |
| H | G | epochs 10->20 | 92.0% | 90.98% | no val gain | More epochs do not improve val. |
| M | C | 6x256 ReLU | 88.0% | 80.10% | overfit | Deep net fits train, generalizes worse. |
| M-sigmoid | M-ReLU | ReLU->sigmoid | 5.0% | 5.43% | vanishing gradient | Gradient ratio 6.17e-5; near majority baseline. |
| M-tanh | M-ReLU | ReLU->tanh | 75.0% | 85.89% | overfit | Train 100%, lower val. |
| M-sigmoid-1 | M-sigmoid | 6 layers->1 layer | 85.0% | 91.01% | stable | Shallow sigmoid learns well. |
| I | C | dropout 0->0.3 | 92.0% | 92.04% | best | Highest val. |
| J | C | weight decay 0->0.0001 | 92.0% | 91.29% | stable | Close to C. |
| K | C | scheduler->cosine | 92.0% | 91.11% | stable | Cosine gives no clear gain. |
| L | C | noise 0->0.05 | 92.0% | 91.21% | stable | Noise close to C. |
| X | C | label smoothing 0->0.05 | 92.0% | 91.29% | stable | Smoothing close to C. |
| final | I | rerun I | 92.0% | 92.04% | reproduced | Reruns selected config. |

## Final model

Configuration I was selected on validation and rerun with seed_offset=0: MLP 1812 -> 128 -> 43, ReLU, SGD lr 0.01, momentum 0.9, dropout 0.3, batch 128, 10 epochs, training-only normalization. It has **237,611 parameters** and **92.04% validation**. Files: submission/model.pt and submission/config.json.

Top validation runs: I 92.04%, final 92.04%, D 91.73%, J 91.29%. Lowest: M-sigmoid 5.43%, A 46.23%, M 80.10%. Test predictions are in submission/predictions.csv; labels were unavailable.

Class 19 Dangerous curve left has F1 0.54 and recall 0.37; its most frequent confusion is Slippery road (18 images). Class 37 Go straight or left is often confused with Ahead only (15 images). STOP recall is 0.99.

## Uncertainty

Three seeds of the best configuration range from 91.01% to 92.04%, a 1.03-point spread. The validation split is fixed, and small differences may be seed noise. Test accuracy cannot be measured without labels.

## Next experiment

Try one change at a time from I, predict before running, and monitor macro-F1 as well as accuracy. Prioritize classes 19, 37, and 40, which have low recall.
