# Reproducing the results

The six-run ablation takes about seven minutes on a CPU. Getting the data is the
slow part: about nine hours to download 13 GB from PhysioNet.

## Environment

Open the repository in VS Code and choose **Dev Containers: Reopen in Container**.
The container has Python 3.12, CPU-only PyTorch, PyHealth's dependencies and the
`physionet` package; it installs the PyHealth fork in editable mode on start.

| Item | Version |
|---|---|
| Base image | `mcr.microsoft.com/devcontainers/python:1-3.12-bookworm` |
| Python | 3.12.11 |
| PyTorch | 2.15.0 (CPU) |
| polars | 1.35.2 |
| PyHealth | fork branch `dreamt-sleep-wake`, rebased on upstream `ce80ef7d` |
| DREAMT | 2.1.0 |

Without the container: `pip install -e PyHealth` in a Python 3.12 environment.

## Data

DREAMT needs a credentialed PhysioNet account and a signed data use agreement
(about 10 minutes). Download and verify the files as described in
[data/README.md](../data/README.md).

## Run

From the `PyHealth` folder:

```bash
# Unit tests, synthetic data only
pytest tests/core/test_sleep_wake_dreamt.py -v

# Ablation on synthetic data, no download needed
python examples/dreamt_sleep_wake_rnn.py

# Quick check on 20 real participants
python examples/dreamt_sleep_wake_rnn.py --root ../data/dreamt/dreamt-2.1.0 --max-patients 20

# The full run reported in docs/results.md
python examples/dreamt_sleep_wake_rnn.py --root ../data/dreamt/dreamt-2.1.0 \
    --num-workers 8 --results-md results.md
```

## Compute

| Step | Time | Notes |
|---|---|---|
| PhysioNet account and data use agreement | ~10 min | One time, per person |
| Docker image build | ~1.5 min | 3.6 GB image, CPU-only PyTorch |
| Data download | ~9 h | 13 GB at PhysioNet's ~0.6 MB/s |
| Checksum verification | Seconds | 101 files |
| Build samples, per run | ~30 s | 8 worker processes |
| Train and evaluate, per run | ~35 s | CPU |
| Full six-run ablation | ~7 min | Peak memory 9.5 GB (main process 1.4 GB) |

Measured on an Intel i9-14900K (32 threads, 62 GB RAM). No GPU is needed. Seed 42
throughout; a same-seed rerun reproduced every number exactly.

PyHealth caches processed samples under `~/.cache/pyhealth/`. That cache is derived
from DREAMT, so delete it when you are done if your data use agreement requires it.
