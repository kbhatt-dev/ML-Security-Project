# CIFAR-10 Machine Learning Security — Part 1

**Author:** Krishna Bhatt  
**Student ID:** 1383840  
**Course:** INFO-6149 — Machine Learning Security

## Project Overview

This project investigates training-time and inference-time attacks against CNN image classifiers using CIFAR-10.

The experiments cover:

- Training a clean CNN baseline.
- Poisoning training data through label flipping.
- Generating white-box FGSM adversarial examples.
- Testing black-box transfer from a surrogate CNN.
- Evaluating clean and poisoned models against PGD.
- Comparing accuracy, attack success rates, confidence scores, and class-level vulnerabilities.

This repository covers **Part 1: vulnerability evaluation**. Defense implementation belongs to Part 2.

## Dataset and Preprocessing

CIFAR-10 contains 60,000 RGB images, each measuring 32 × 32 pixels, across ten classes:

`airplane`, `automobile`, `bird`, `cat`, `deer`, `dog`, `frog`, `horse`, `ship`, and `truck`.

The original training and testing partitions are combined and repartitioned to meet the assignment's 70/30 development-test requirement.

| Set | Images | Purpose |
|---|---:|---|
| Training | 33,600 | Model training |
| Validation | 8,400 | Early stopping and model selection |
| Test | 18,000 | Clean test evaluation |

Training and validation together form the 70% development portion. Validation uses 20% of that portion.

Preprocessing includes:

- Stratified splitting with random seed `999`.
- Scaling pixel values from `[0, 255]` to `[0, 1]`.
- Converting images to channel-first format: `(3, 32, 32)`.
- Saving split indices for reuse across experiments.

Adversarial experiments use a fixed, class-balanced subset of **1,000 test images**, with 100 images per class.

## Models and Training

### Target CNN

The target model contains:

- Three convolutional layers with 32, 64, and 128 output channels.
- ReLU activations and max pooling.
- Two fully connected layers.
- Ten output logits.

**Total parameters:** 356,810.

### Surrogate CNN

The surrogate uses a separate architecture and initialization:

- Two convolutional layers with 16 and 32 output channels.
- ReLU activations and max pooling.
- Two fully connected layers.
- Initialization seed `1009`.

The surrogate uses the same labelled training split as the target. This represents an attacker with access to the training data, but without access to target weights or gradients during transfer-attack generation.

### Training Settings

- Optimizer: Adam.
- Learning rate: `0.001`.
- Loss: cross-entropy.
- Batch size: `64`.
- Maximum epochs: `30`.
- Early stopping: five consecutive epochs without lower validation loss.
- Restore the checkpoint with the lowest validation loss.

Each poisoned CNN starts from fresh weights using the same initialization seed and training settings as the clean baseline.

## Experiments

### Phase 1 — Dataset Preparation

Load and inspect CIFAR-10, normalize pixels, and create reproducible training, validation, and test splits.

### Phase 2 — Clean Baseline

Train the target CNN and evaluate accuracy, class recall, and the confusion matrix.

### Phase 3 — Label-Flipping Poisoning

Replace selected training labels with different class labels while leaving image pixels unchanged.

| Contamination | Flipped training labels |
|---|---:|
| 5% | 1,680 |
| 10% | 3,360 |
| 14% | 4,704 |

All contamination levels remain below 15%. Higher levels include the samples flipped at lower levels.

Original validation and test labels remain clean. A separate validation-label copy with 14% corrupted labels is used to measure agreement with incorrect labels. This agreement is reported separately from true accuracy.

### Phase 4 — Inference-Time Attacks

**White-box FGSM:** generate untargeted examples using the target's gradients through SecML's `CFoolboxFGM` wrapper.

**Black-box surrogate transfer:** generate FGSM examples using surrogate gradients, then evaluate the completed examples against the target without using target gradients.

Both use:

- L-infinity perturbation budgets: `0`, `0.01`, `0.03`, `0.05`, and `0.10`.
- Pixel bounds: `[0, 1]`.
- The same fixed 1,000-image test subset.

### Phase 5 — Comprehensive Evaluation

- Evaluate fixed surrogate examples against all clean and poisoned CNNs.
- Add direct white-box PGD-L∞ against each evaluated model.
- Plot accuracy against perturbation budget and poisoning amount.
- Inspect local prediction changes along selected clean-to-PGD image paths.

PGD uses 40 steps, step size `epsilon / 4`, and one random start.

## Results

### Clean Test Performance After Label Flipping

Evaluated on all **18,000 clean test images**.

| Training contamination | Test accuracy | Drop from clean baseline |
|---|---:|---:|
| 0% | 71.82% | — |
| 5% | 71.26% | 0.56 pp |
| 10% | 69.62% | 2.19 pp |
| 14% | 68.76% | 3.06 pp |

Drops are calculated from unrounded measurements.

### White-Box and Black-Box Attacks

Evaluated against the clean target on the **1,000-image subset**. Its clean accuracy is **69.10%**.

| Epsilon | White-box FGSM accuracy | Black-box transfer accuracy |
|---:|---:|---:|
| 0.00 | 69.10% | 69.10% |
| 0.01 | 28.50% | 58.30% |
| 0.03 | 3.30% | 39.10% |
| 0.05 | 0.70% | 21.80% |
| 0.10 | 0.20% | 7.40% |

At epsilon `0.03`:

- White-box attack success rate: **95.22%**.
- Black-box target attack success rate: **43.42%**.
- Conditional transfer rate: **36.29%**, or 192 of 529 eligible successful surrogate attacks.

### PGD Against Clean and Poisoned Models

Evaluated on the same **1,000-image subset**.

| Training contamination | Clean accuracy | PGD accuracy, ε = 0.01 | PGD accuracy, ε = 0.03 |
|---|---:|---:|---:|
| 0% | 69.10% | 21.90% | 0.20% |
| 5% | 68.40% | 22.10% | 0.40% |
| 10% | 66.20% | 21.30% | 0.00% |
| 14% | 65.80% | 24.10% | 0.40% |

At epsilon `0.05` and `0.10`, PGD accuracy was **0% for all four models** on this subset.

## Evaluation Metrics

- **Accuracy:** fraction of correctly classified images.
- **Class recall:** fraction of images of a true class correctly classified.
- **Accuracy drop:** clean accuracy minus adversarial accuracy, in percentage points.
- **Attack success rate:** fraction of initially correct predictions that become incorrect.
- **Conditional transfer rate:** among images initially correct for both models and successfully attacked on the surrogate, the fraction also misclassified by the target.
- **Confidence distributions:** true-class and maximum softmax scores.

Softmax scores are not calibrated probabilities of correctness.

## Main Findings

- Increasing label contamination reduced overall clean test accuracy in the observed runs.
- White-box FGSM was stronger than surrogate transfer at every nonzero budget tested.
- Surrogate examples transferred to the target without using target gradients during generation.
- Direct PGD successfully attacked almost all initially correct images at epsilon `0.03`.
- Slightly better performance of some poisoned models against fixed transfer examples does not establish label flipping as a defense.
- High softmax confidence did not guarantee correct adversarial predictions.

## Project Folders

| Path | Contents |
|---|---|
| `notebooks/` | Main experiment notebook |
| `data/raw/` | Downloaded CIFAR-10 files |
| `data/processed/` | Split indices and poisoning/subset records |
| `models/` | Saved model checkpoints |
| `results/metrics/` | JSON summaries, predictions, and attack arrays |
| `results/figures/` | Confusion matrices and analysis figures |
| `src/` | Reserved for reusable modules |
| `report/` | Report and presentation materials |
| `requirements.txt` | Recorded environment dependencies |

The current implementation is notebook-based. Organizing reusable code into `src/` remains a submission preparation task.

## Environment

The experiments were run on Windows with a CPU-only environment.

| Component | Version |
|---|---|
| Python | 3.10.11 |
| PyTorch | 2.8.0+cpu |
| Torchvision | 0.23.0+cpu |
| NumPy | 1.26.4 |
| Scikit-learn | 1.7.2 |
| SecML | 0.15.6 |
| Foolbox | 3.3.4 |

Training uses PyTorch directly to implement validation-based early stopping. Attack generation follows the lecture's SecML/Foolbox wrapper approach.

## Running the Project

1. Open the repository folder in VS Code.
2. Select the configured course environment as the notebook kernel.
3. Open the Part 1 notebook in `notebooks/`.
4. For a first execution, follow the notebook sections in order.
5. When returning after a kernel restart, use the **Restore Saved Setup After Restarting the Kernel** section to reload existing data, indices, and target weights.

The restoration section does not restore every later-phase variable. Run the relevant model-loading cells before continuing later evaluations.

**Avoid Run All when continuing existing work:** it repeats training and attack generation and may overwrite saved results.

If training is interrupted, rerun its model-preparation cell before restarting the training loop. Otherwise, training continues from existing weights.

Model checkpoints and generated result files must be available locally for saved-result analysis.

## Limitations

- One training seed and one nested poisoning realization were evaluated.
- Adversarial evaluation uses a 1,000-image subset.
- The surrogate shares the target's labelled training split.
- PGD uses one random start and 40 steps.
- Confidence scores are not calibrated.
- Boundary inspection covers five selected examples along sampled one-dimensional paths.
- Corrupted-validation label agreement is not true accuracy or attack success rate.
- Results demonstrate vulnerabilities, not certified robustness or defense effectiveness.

## References

- [CIFAR-10 dataset](https://www.cs.toronto.edu/~kriz/cifar.html)
- [SecML repository](https://github.com/pralab/secml)
- [Foolbox repository](https://github.com/bethgelab/foolbox)
- Course lecture and lab notebooks supplied for INFO-6149.