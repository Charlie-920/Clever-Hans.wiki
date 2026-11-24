# Development Log

## 15 November 2026 - First Fashion-MNIST data handoff

Charlie delivered the clean training set, the patched training set, and the clean test set.

Codex helped write the data loader and check the images.

[Code change](https://github.com/Charlie-920/Clever-Hans/commit/63b6281f704d81aee054f6090618939280e51be5) | [Review issue](https://github.com/Charlie-920/Clever-Hans/issues/1)


## 24 November 2026 - NB1 clean-data baseline

Hugo ran the clean Fashion-MNIST baseline using a small CNN. Three learning rates were compared: 0.0003, 0.001 and 0.003. The selected learning rate was 0.003, based on validation accuracy.

The baseline used training seeds 0, 1 and 2. Mean test accuracy was 90.03%, with a sample standard deviation of 0.157 percentage points. Model checkpoints, training histories and data split indices were saved. QUICK mode completed locally in approximately 1.3 seconds. The final clean-kernel check in condaenv/dl2026 is still pending.

[NB1 notebook](https://github.com/Charlie-920/Clever-Hans/blob/NB1/NB1_baseline.ipynb) | [Cached results](https://github.com/Charlie-920/Clever-Hans/tree/NB1/results/nb1/51d47e24908a)