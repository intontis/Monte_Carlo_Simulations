# CI Pipeline — Automated Testing, Container Validation & Publishing

This document explains how the repository's CI pipeline connects Python testing, container image validation, and image publishing to GitHub Container Registry (GHCR).

The workflow is defined in [`.github/workflows/tests.yml`](.github/workflows/tests.yml) and it uses three stages:

1. **Stage 1 — Python validation:** test the project across Python versions on pull requests.
2. **Stage 2 — Container validation:** build the image and verify the packaged application.
3. **Stage 3 — Image publishing:** authenticate to GHCR, tag the image, and publish it when code is pushed to `main`.

## Pipeline at a glance

```mermaid
flowchart TD
    A["GitHub event<br/>Pull request to main or push to main"] --> B{"Which event?"}

    B -->|"Pull request"| S1["STAGE 1<br/>Python test matrix<br/>3.12 · 3.13 · 3.14"]
    S1 --> T1["Ruff linting<br/>pytest + 80% coverage gate"]
    T1 --> Q1{"All Python matrix tests pass?"}
    Q1 -->|No| FAIL["Workflow fails"]
    Q1 -->|Yes| S2

    B -->|"Push to main"| SKIP["Python matrix job is skipped"]
    SKIP --> S2

    S2["STAGE 2<br/>Build container image"] --> SMOKE["CLI smoke test<br/>run_simulation.py --help"]
    SMOKE --> Q2{"Which event?"}
    Q2 -->|"Pull request"| PTEST["Run pytest inside the built container"]
    PTEST --> DONE["Container validation complete<br/>No image is published"]
    Q2 -->|"Push to main"| S3["STAGE 3<br/>Authenticate to GHCR"]
    S3 --> TAG["Tag image<br/>latest + sha-commit"]
    TAG --> PUSH["Push both tags to GHCR"]
    PUSH --> PUBLISHED["Image published"]

    style S1 fill:#e8f1ff,stroke:#3973ac,color:#17365d
    style S2 fill:#e8f1ff,stroke:#3973ac,color:#17365d
    style S3 fill:#e8f1ff,stroke:#3973ac,color:#17365d
    style PUBLISHED fill:#e4f5e9,stroke:#39845a,color:#174d2b
    style FAIL fill:#fde8e7,stroke:#bb3b35,color:#7f1d1d
```

### Important: pull-request validation vs. publishing run

The complete Python test matrix and the pytest-inside-container check are configured to run on **pull requests targeting `main`**. The container job then builds the image and runs the CLI smoke test.

On a subsequent **push to `main`**, the Python matrix is skipped. The container job builds the image again, runs the CLI smoke test, and then publishes it to GHCR. The current workflow does **not** rerun the Python matrix or pytest-inside-container check during that publishing run. The full pull-request validation is therefore the pre-merge quality gate; the push-to-main run is the publishing path.

## Stage 1 — Python validation

For a pull request targeting `main`, the `test` job runs three independent matrix executions:

- Python 3.12
- Python 3.13
- Python 3.14

Each execution checks out the repository, sets up its selected Python version, installs dependencies and CI tools, and runs the following checks.

### 1.1 Ruff linting

```bash
ruff check --select F .
```

This runs Ruff's `F` rule family (Pyflakes-style checks) across the repository.

### 1.2 pytest with coverage enforcement

```bash
python -m pytest -v \
  --cov=scattering \
  --cov-report=term-missing \
  --cov-fail-under=80
```

This runs the automated test suite, reports missing coverage for `scattering.py`, and fails the job if coverage is below **80%**.

All three Python matrix executions must succeed for the pull-request test job to pass. The container job depends on the test job and, for pull requests, proceeds only when the matrix succeeds.

## Stage 2 — Container build and validation

The `container` job builds an image from the repository's [`Dockerfile`](Dockerfile):

```bash
docker build -t monte-carlo-simulations:ci .
```

The Dockerfile uses `python:3.14-slim`, installs dependencies from `requirements.txt` and `requirements-notebooks.txt`, copies the project into the image, configures group-compatible permissions, and runs the container as the non-root user `10001:0`.

### 2.1 CLI smoke test

The workflow starts the image with its default command:

```bash
docker run --rm monte-carlo-simulations:ci --help
```

The Dockerfile defines the entry point as `python run_simulation.py` and the default argument as `--help`. This smoke test verifies that the packaged simulation runner starts and exposes its command-line interface.

This check runs for both pull-request and push-to-main events.

### 2.2 pytest inside the built container

For pull requests, the workflow also runs:

```bash
docker run --rm \
  --entrypoint python \
  monte-carlo-simulations:ci \
  -m pytest -v
```

The `--entrypoint python` option overrides the image's normal `run_simulation.py` entry point for this invocation. pytest therefore runs using the Python environment installed inside the newly built image, rather than the GitHub Actions runner's Python environment.

This checks that the packaged environment can import the project and execute its tests. The container test step runs pytest but does not apply the separate 80% coverage threshold from Stage 1.

**Event-specific behaviour:** in the current workflow, this pytest-inside-container step is conditional on a pull-request event. It is not repeated in the push-to-main publishing run.

## Stage 3 — Publish the image to GHCR

Image publishing is configured for a **push to the `main` branch**. Pull-request runs build and validate the image but do not publish it.

### 3.1 Authenticate to GHCR

The workflow uses the `docker/login-action` to log in to GitHub Container Registry:

- **Registry:** `ghcr.io`
- **Username:** `${{ github.actor }}`
- **Password:** `${{ secrets.GITHUB_TOKEN }}`
- **Permission:** `packages: write` for the container job

This is the workflow's explicit registry login. GitHub Actions also uses its automatically provided token for repository checkout; that checkout access is separate from the GHCR login.

### 3.2 Tag the image

The workflow creates two tags for the same built image:

| Tag | Purpose |
|---|---|
| `latest` | A convenient reference to the most recently published image from `main`. |
| `sha-<commit-sha>` | Identifies the image built from a particular commit. |

### 3.3 Push the image

The image is published to:

```text
ghcr.io/intontis/monte-carlo-simulations:latest
ghcr.io/intontis/monte-carlo-simulations:sha-<commit-sha>
```

The commit-specific tag makes it possible to refer to an image associated with a particular source revision, while `latest` provides a convenient reference to the newest published image.

## 3.4 Verify the published image locally

The published image can be pulled and inspected with Podman or Docker. For example, using Podman:

```bash
podman pull ghcr.io/intontis/monte-carlo-simulations:latest
```

Check that the simulation runner starts:

```bash
podman run --rm \
  ghcr.io/intontis/monte-carlo-simulations:latest \
  --help
```

Run pytest using the Python environment inside the published image:

```bash
podman run --rm \
  --entrypoint python \
  ghcr.io/intontis/monte-carlo-simulations:latest \
  -m pytest -v
```

These are manual verification commands; they do not change which checks the GitHub Actions publishing run performs. If the GHCR package is private, authenticate to the registry before pulling it.

## Main files involved

| File | Role in the pipeline |
|---|---|
| [`.github/workflows/tests.yml`](.github/workflows/tests.yml) | Defines workflow triggers, the Python test matrix, container validation, and GHCR publishing. |
| [`Dockerfile`](Dockerfile) | Defines the image base, dependencies, application files, runtime permissions, and default entry point. |
| [`.dockerignore`](.dockerignore) | Excludes Git metadata, Python caches, virtual environments, development caches, and local environment files from the build context. |
| [`requirements.txt`](requirements.txt) | Defines core Python dependencies, including pytest. |
| [`requirements-notebooks.txt`](requirements-notebooks.txt) | Defines notebook execution dependencies used by the packaged simulation environment. |
| [`run_simulation.py`](run_simulation.py) | Provides the command-line entry point used by the container smoke test. |
| [`tests/`](tests/) | Contains the automated Python tests executed by the workflow. |
| [`scattering.py`](scattering.py) | Python module whose test coverage is measured by the Stage 1 coverage gate. |

---

**Summary:** Pull requests to `main` run the Python 3.12/3.13/3.14 matrix, enforce the 80% coverage threshold, build the image, run the CLI smoke test, and execute pytest inside the container. Pushes to `main` rebuild the image, run the CLI smoke test, authenticate to GHCR, and publish `latest` and commit-specific tags. In the current configuration, the full test suite is not rerun in the push-to-main publishing event.
