# Development Log

## 1 December 2026 - Branch review

Charlie checked the main, NB1 and NB2 branches against the course requirements.

Codex ran NB1 and NB2 in fresh local kernels and checked the saved results.

[NB1](https://github.com/Charlie-920/Clever-Hans/blob/c6989441df907049bf85d61d580d9f0e645b1c03/NB1_baseline.ipynb) | [NB2](https://github.com/Charlie-920/Clever-Hans/blob/242c0e7773f37306baeaf105ff56c74bb2a9d769/NB2_experiments.ipynb)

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

## 2 December 2026 - NB1 improvements and course-environment verification

Hugo updated NB1 with explanations, a seed-accuracy plot, clearer error messages, relative-path output and separate training/execution provenance. The original learning-rate protocol and cached baseline results were retained.

The updated notebook was tested in the dl2026 course environment with Python 3.13.11 and PyTorch 2.10.0+cu130. All eight code cells executed in order without errors. Total elapsed time, including imports, was 4.40 seconds. The notebook and automatic execution record were uploaded to the NB1 branch.

[Code change](https://github.com/Charlie-920/Clever-Hans/commit/9afeb77) | [Execution record](https://github.com/Charlie-920/Clever-Hans/blob/NB1/results/nb1/51d47e24908a/quick_run_record.json)

## 2 December 2026 - NB2 cached-results check and seed analysis

Chenxi updated NB2 with a `QUICK = True` entry point that reads the saved results without downloading Fashion-MNIST, training a model or re-evaluating the test images. The notebook now generates its result tables from `summary.json`, reports each of the three training seeds and the mean and minimum–maximum range, and distinguishes the 90% patched / 10% clean condition from a wrong-position-patch sensitivity check. The learning-rate grid remains 0.0003, 0.001 and 0.003; NB2 selects its learning rate on its own patched validation split.

Chenxi ran QUICK in the local Python 3.11 project environment and inspected the results. The saved notebook has 11 code cells executed in order without errors. With 100% patched training, mean clean accuracy was 41.10%, while wrong-patch accuracy ranged from 0.20% to 11.15% across seeds, despite 100% correct-patch accuracy. These are cached results from the existing experiment, not a new FULL training run. A fresh-kernel check in the university `condaenv/dl2026` environment remains pending.

AI use: Codex assisted with the QUICK code, generated result tables and explanatory text. Chenxi ran the notebook and inspected the displayed results; the saved numbers were also checked against `summary.json` during this review. This entry records that assistance; each member's full AI-use account will be completed separately in the final project log.

[NB2 change](https://github.com/Charlie-920/Clever-Hans/commit/b97b82b3ac35d2469175ddd7c09efaf87df88273) | [Cached summary](https://github.com/Charlie-920/Clever-Hans/blob/NB2/results/nb2/d938485b180f/summary.json)
