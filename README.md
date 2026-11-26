# DREAMT Sleep/Wake Detection for PyHealth

`SleepWakeDREAMT` is a new [PyHealth](https://github.com/sunlabuiuc/PyHealth) task.
It turns overnight wristband recordings from the DREAMT dataset into labeled,
30-second awake-or-asleep examples that any PyHealth model can train on.

Across all 100 DREAMT participants, context mattered more than adding sensors.
With five epochs (2.5 minutes) of context on either side, the accelerometer alone
came within 0.02 of all seven wristband channels on every measure.

| Context (k) | Sensors | F1 | AUROC | Kappa |
|---|---|---|---|---|
| 0 | Accelerometer only | 0.390 | 0.719 | 0.298 |
| 0 | All 7 channels | 0.432 | 0.764 | 0.313 |
| 2 | Accelerometer only | 0.507 | 0.780 | 0.397 |
| 2 | All 7 channels | 0.517 | 0.805 | 0.397 |
| 5 | Accelerometer only | 0.511 | 0.808 | 0.406 |
| 5 | All 7 channels | **0.529** | **0.815** | **0.418** |

Test set: 21 participants, 16,223 epochs, 21% wake. Full results and limitations
are in [docs/results.md](docs/results.md).

## Background

Wearable sleep trackers are mostly built and tested on healthy people. They can
misjudge sleep for people with sleep apnea or obesity. DREAMT pairs an Empatica E4
wristband with polysomnography (PSG), the overnight lab test in which sleep experts
label every 30 seconds, for 100 adults at a sleep disorders clinic.

This project reproduces and extends part of:

> Wang, W. K., et al. "Addressing Wearable Sleep Tracking Inequity: A New Dataset and
> Novel Methods for a Population with Sleep Disorders." *Proceedings of the
> Conference on Health, Inference, and Learning (CHIL)*, PMLR 248:380–396, 2024.
> <https://proceedings.mlr.press/v248/wang24a.html>

PyHealth already loads DREAMT, but it had no task that turns the recordings into
training examples. The paper also leaves two questions open: do the extra wristband
sensors improve on the accelerometer alone, and how much surrounding context should
a model see?

## What the task does

For each participant, `SleepWakeDREAMT`:

1. Reads the 64 Hz recording, keeping only the selected sensor channels and the
   sleep stage.
2. Cuts it into 30-second epochs aligned to the PSG scoring grid.
3. Computes the mean, standard deviation, minimum and maximum of each channel.
4. Labels each epoch wake (1) or sleep (0) from the stage scored by the experts.
5. Optionally adds the features of the k epochs before and after (the context window).
6. Attaches the participant's apnea severity and obesity status, the groups the
   paper studies.

```python
from pyhealth.datasets import DREAMTDataset, PatientSplit
from pyhealth.tasks import SleepWakeDREAMT

dataset = DREAMTDataset(root="data/dreamt/dreamt-2.1.0")
task = SleepWakeDREAMT(context_window=2)           # all 7 channels by default
train, val, test = dataset.set_task(
    task, split=PatientSplit(ratios=(0.7, 0.1, 0.2), seed=42)
)
```

## Code

The code lives on a branch of our PyHealth fork, included here as the `PyHealth`
submodule.

| File | What it is |
|---|---|
| [`pyhealth/tasks/sleep_wake_dreamt.py`](https://github.com/allen0x2a/PyHealth/blob/dreamt-sleep-wake/pyhealth/tasks/sleep_wake_dreamt.py) | The task |
| [`tests/core/test_sleep_wake_dreamt.py`](https://github.com/allen0x2a/PyHealth/blob/dreamt-sleep-wake/tests/core/test_sleep_wake_dreamt.py) | 15 unit tests on synthetic data |
| [`examples/dreamt_sleep_wake_rnn.py`](https://github.com/allen0x2a/PyHealth/blob/dreamt-sleep-wake/examples/dreamt_sleep_wake_rnn.py) | The six-run ablation with PyHealth's RNN |
| [`docs/api/tasks/pyhealth.tasks.SleepWakeDREAMT.rst`](https://github.com/allen0x2a/PyHealth/blob/dreamt-sleep-wake/docs/api/tasks/pyhealth.tasks.SleepWakeDREAMT.rst) | API documentation page |

## Quick start

No data download is needed for the tests or the synthetic example.

```bash
git clone --recurse-submodules https://github.com/allen0x2a/dreamt-sleep-wake.git
cd dreamt-sleep-wake/PyHealth
pip install -e .
pytest tests/core/test_sleep_wake_dreamt.py      # 15 tests, under a second
python examples/dreamt_sleep_wake_rnn.py         # ablation on synthetic data, about a minute
```

The repository also includes a VS Code dev container with the exact environment.
To run on the real data, see [docs/reproduce.md](docs/reproduce.md).

## Compute

Everything runs on a CPU; no GPU is needed. On one desktop (Intel i9-14900K, 62 GB
RAM), the six-run ablation on all 100 participants takes about seven minutes. Peak
memory is 9.5 GB with eight worker processes. A same-seed rerun reproduces every
number exactly.

## Authors

Andrae Allen, Hita Pullur, and Claude

DREAMT data is not included and must not be redistributed; see
[data/README.md](data/README.md).
