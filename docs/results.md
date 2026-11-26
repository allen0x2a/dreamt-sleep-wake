# Results

Context helped more than extra sensors. The extra sensors' advantage shrank as the
context window grew, and at five epochs on each side the two sensor sets tied.

## Setup

- **Data:** DREAMT 2.1.0, all 100 participants, split by person into 70 training,
  9 validation and 21 test participants (55,894 / 8,073 / 16,223 epochs; 27%, 18%
  and 21% wake).
- **Task settings:** context window k = 0, 2 or 5 epochs on each side, crossed with
  two sensor sets: the accelerometer alone (ACC_X, ACC_Y, ACC_Z) or all seven E4
  channels (adding HR, TEMP, EDA and BVP). Six runs in total.
- **Model:** PyHealth's `RNN` with hidden size 64, trained for 5 passes over the data
  (learning rate 0.001, batch size 128, seed 42). The checkpoint with the best
  validation AUROC was scored on the test participants.
- **Measures:** F1 for the wake class, AUROC and Cohen's kappa.
- **Paired runs:** every run used the same samples; the example script checks this
  and stops if they differ.

The task gives each epoch one flat feature vector, so the RNN sees a sequence of
length 1. In effect it is a feed-forward classifier on the concatenated features
of the 2k + 1 epochs; a larger k widens its input rather than lengthening the
sequence.

## Results

| Context (k) | Sensors | Features | F1 | AUROC | Kappa |
|---|---|---|---|---|---|
| 0 | Accelerometer only | 12 | 0.390 | 0.719 | 0.298 |
| 0 | All 7 channels | 28 | 0.432 | 0.764 | 0.313 |
| 2 | Accelerometer only | 60 | 0.507 | 0.780 | 0.397 |
| 2 | All 7 channels | 140 | 0.517 | 0.805 | 0.397 |
| 5 | Accelerometer only | 132 | 0.511 | 0.808 | 0.406 |
| 5 | All 7 channels | 308 | **0.529** | **0.815** | **0.418** |

## Findings

- **Context helped most.** From k = 0 to k = 5, F1 rose by 0.10 to 0.12 and kappa by
  about 0.1 for both sensor sets.
- **The extra sensors mattered less as context grew.** Their AUROC advantage over
  the accelerometer fell from +0.045 at k = 0 to +0.025 at k = 2 and +0.007 at k = 5.
- **At k = 5 the sensor sets tied.** They were within 0.02 on every measure. A
  rerun that changed only 0.2% of the labels reversed two of the three differences,
  so gaps of this size are within run-to-run noise. The all-channel model also has
  2.3 times as many inputs for the same model size and training budget.
- **All runs scored below the paper's best model** (F1 0.823, AUROC 0.926, kappa
  0.694), as expected from the differences below.

## Why this extends the paper

The paper trains every model on all E4 sensors and never compares sensor subsets,
although its motivation is that most wearable datasets use the accelerometer alone.
Its temporal context is fixed (smoothing, moving-window variance and an optional
LSTM post-processing step); it never varies the size of the input window.

## Differences from the paper

| | This project | Wang et al. (2024) |
|---|---|---|
| Features | Mean, SD, min, max per channel and epoch | Engineered features |
| Model | PyHealth RNN | Boosted trees with random effects, optional LSTM post-processing |
| Evaluation | One person-level split | 5-fold cross-validation |
| Participants | All 100 | 80, after excluding those with over 20% artifact epochs |

The numbers are therefore not directly comparable to the paper's Table 2.

## A data-quality finding

DREAMT recordings do not start on a PSG epoch boundary. Cutting 30-second epochs
from the first row made 12.1% of epochs (12,816 of 105,960) contain more than one
scored stage, and 5.6% contained both wake and sleep. In 3 of the 100 recordings,
the scoring grid also shifts once after a gap. The task aligns each stretch of the
recording to the grid separately, which leaves 0 of 105,957 epochs with mixed
stages.

## Limitations

- One split with 21 test participants and no confidence intervals.
- Simple statistics, not the paper's engineered features.
- No exclusion of participants with many artifact epochs.
- The RNN does not step through epochs; a sequence-shaped input is future work.

## Future work

- Participant-level bootstrap confidence intervals for the paired differences.
- A sequence-shaped input, so the RNN steps through the 2k + 1 epochs.
- A raw-signal model, such as PyHealth's ContraWR, on the 64 Hz data.
