# Development environment for the SleepWakeDREAMT PyHealth task.
# Build context is the repo root (see devcontainer.json), so PyHealth/ is visible.

FROM mcr.microsoft.com/devcontainers/python:1-3.12-bookworm

# CPU-only PyTorch. Installing it first stops PyHealth's dependency list from
# pulling the multi-GB CUDA build. Override with --build-arg if you have a GPU.
ARG TORCH_INDEX_URL=https://download.pytorch.org/whl/cpu

ENV PIP_NO_CACHE_DIR=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1 \
    PYTHONUNBUFFERED=1

RUN pip install "torch>=2.10" torchvision --index-url "${TORCH_INDEX_URL}"

# Install PyHealth's dependencies (not PyHealth itself) from the fork's
# pyproject.toml. PyHealth is installed editable when the container starts,
# so code edits take effect without a rebuild.
COPY PyHealth/pyproject.toml /tmp/pyhealth/pyproject.toml
RUN python -c "import tomllib; d = tomllib.load(open('/tmp/pyhealth/pyproject.toml', 'rb')); print('\n'.join(d['project']['dependencies']))" \
        > /tmp/pyhealth/requirements.txt \
    && pip install -r /tmp/pyhealth/requirements.txt \
    && pip install pytest black flake8 physionet
