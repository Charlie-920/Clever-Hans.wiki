# Development Log

## 15 November 2026 - First Fashion-MNIST data handoff

Charlie delivered the clean training set, the patched training set, and the clean test set.

Codex helped write the data loader and check the images.

[Code change](https://github.com/Charlie-920/Clever-Hans/commit/63b6281f704d81aee054f6090618939280e51be5) | [Review issue](https://github.com/Charlie-920/Clever-Hans/issues/1)


## 24 November 2026 - NB1 clean-data baseline

Hugo ran the clean Fashion-MNIST baseline using a small CNN. Three learning rates were compared: 0.0003, 0.001 and 0.003. The selected learning rate was 0.003, based on validation accuracy.

The baseline used training seeds 0, 1 and 2. Mean test accuracy was 90.03%, with a sample standard deviation of 0.157 percentage points. Model checkpoints, training histories and data split indices were saved. QUICK mode completed locally in approximately 1.3 seconds. The final clean-kernel check in condaenv/dl2026 is still pending.

[NB1 notebook](https://github.com/Charlie-920/Clever-Hans/blob/NB1/NB1_baseline.ipynb) | [Cached results](https://github.com/Charlie-920/Clever-Hans/tree/NB1/results/nb1/51d47e24908a)


## 25 November 2026 - NB1 course environment check

Hugo tested NB1 with QUICK = True in the dl2026 course environment, using Python 3.13.11 and PyTorch 2.10.0+cu130. All seven code cells executed in order without errors. Cached results and model weights loaded successfully, and the small training example completed.

The notebook's internal timer reported 2.0 seconds. The notebook containing the saved course-environment outputs was uploaded to the NB1 branch.

[Code change](https://github.com/Charlie-920/Clever-Hans/commit/c698944) | [NB1 notebook](https://github.com/Charlie-920/Clever-Hans/blob/NB1/NB1_baseline.ipynb)

## 25 November 2026 - NB2 hypotheses

Chenxi committed H1 and H2 before running the NB2 experiments. They predict higher accuracy with the correct patch and lower accuracy when the patch indicates the wrong class.

[Hypotheses commit](https://github.com/Charlie-920/Clever-Hans/commit/a7bb00f)

## 30 November 2026 - First NB2 experiment

Chenxi implemented the white-patch experiment: independent learning-rate selection, three training seeds, clean/correct/wrong-patch tests, and an additional 90% patched / 10% clean condition. The first results were available for planning NB3 exercises.

[Code change](https://github.com/Charlie-920/Clever-Hans/commit/d40588f)

## 1 December 2026 - NB2 saved results

Chenxi reran NB2 and saved the checkpoints and `summary.json`. The selected learning rate was 0.003. Across three seeds, the 100% patched models averaged 41.10% on clean images, 4.48% on wrong-patch images, and followed the false patch on 88.58% of those images.

[Results change](https://github.com/Charlie-920/Clever-Hans/commit/956bff6) | [Cached results](https://github.com/Charlie-920/Clever-Hans/tree/NB2/results/nb2/d938485b180f)

## 1 December 2026 - Branch review

Charlie checked the main, NB1 and NB2 branches against the course requirements. Codex ran NB1 and NB2 in fresh local kernels and checked the saved results.

[NB1](https://github.com/Charlie-920/Clever-Hans/blob/c6989441df907049bf85d61d580d9f0e645b1c03/NB1_baseline.ipynb) | [NB2](https://github.com/Charlie-920/Clever-Hans/blob/242c0e7773f37306baeaf105ff56c74bb2a9d769/NB2_experiments.ipynb)

## 2 December 2026 - NB1 improvements and course-environment verification

Hugo updated NB1 with explanations, a seed-accuracy plot, clearer error messages, relative-path output and separate training/execution provenance. The original learning-rate protocol and cached baseline results were retained.

The updated notebook was tested in the dl2026 course environment with Python 3.13.11 and PyTorch 2.10.0+cu130. All eight code cells executed in order without errors. Total elapsed time, including imports, was 4.40 seconds. The notebook and automatic execution record were uploaded to the NB1 branch.

[Code change](https://github.com/Charlie-920/Clever-Hans/commit/9afeb77) | [Execution record](https://github.com/Charlie-920/Clever-Hans/blob/NB1/results/nb1/51d47e24908a/quick_run_record.json)

## 2 December 2026 - NB2 QUICK and seed analysis

Chenxi added QUICK loading and per-seed results with mean and minimum–maximum ranges. In the local Python 3.11 environment, all 11 code cells ran in order without errors; wrong-patch accuracy under 100% patched training ranged from 0.20% to 11.15%. The `dl2026` course-kernel check is still pending.

Codex assisted with the QUICK code and explanation; Chenxi ran the notebook and checked its output.

[Code change](https://github.com/Charlie-920/Clever-Hans/commit/b97b82b3ac35d2469175ddd7c09efaf87df88273) | [NB2 notebook](https://github.com/Charlie-920/Clever-Hans/blob/NB2/NB2_experiments.ipynb)
