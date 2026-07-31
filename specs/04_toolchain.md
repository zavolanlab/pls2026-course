---
title: "Toolchain — what students use, and where it runs"
subtitle: "Programming for Life Sciences"
---

Every tool the course introduces, why it is there, and how it is run. The week each becomes
required is given by the requirement ID in the last column — see
[Engineering Requirements](03_engineering_requirements.md); it is not repeated here.

**Who runs what.** *Student* means on their own laptop. *CI* means automatically on a
server whenever code is pushed. *Instructor* means it is used to prepare or grade material,
not by students.

Nothing here needs administrator rights on your laptop, and nothing here needs a compute cluster.
Where a tool could have required either, it is arranged so that it does not — the two places that
matter are conda, below, and the container image, which is built on GitHub's machines.

## Core toolchain

| Tool | Purpose | How and where it runs | Who | Req |
|---|---|---|---|---|
| **Python 3.11+** | The language everything is written in | Local interpreter, inside a project environment | Student | — |
| **git** | Version control; the project's history and the record of who changed what, when and why | Command line, locally | Student | E1 |
| **GitHub** | Remote copy of the repository; pull requests; issues; code review; and, from Week 11, the machines that build and run the container image | Web + `git clone`/`push`/`pull`; the commands and the two ways to authenticate are in the [git reference](06_git_reference.md) | Student, instructor | E1, E9 |
| **conda** or **venv** | Reproducible environment: pins the interpreter and package versions | Command line, locally; the environment file is committed. Installed via **Miniforge** (<https://conda-forge.org/download/>) — home directory, no administrator rights, conda-forge by default. Not Anaconda Distribution: see below | Student | E1 |
| **JupyterLab** | The weekly hands-on notebooks | Locally, in the project environment | Student | — |
| **ruff** (or **black** + **flake8**) | Formats code and flags style problems and simple errors | Command line locally; also enforced in CI | Student, CI | E3 |
| **pytest** | Runs the test suite | `pytest` locally; automatically in CI on every push | Student, CI | E6 |
| **argparse** (stdlib) or **click** | Turns the program into a command-line tool with `--help` | Part of the student's own code | Student | E7 |
| **PyYAML** or **tomllib** | Reads the configuration file that replaces hard-coded parameters | Part of the student's own code | Student | E7 |
| **GitHub Actions** | Builds the container image (Week 11) and runs the tests and the linter on every push (Week 12), in a clean environment | On the hosting provider's servers; configured by a file in the repository | CI | E9 |
| **Container image**, from a `Dockerfile` | Packages the whole software stack so the analysis runs identically elsewhere. The `Dockerfile` is the committed artifact; the image format (OCI) is an open standard | **Built and run by GitHub Actions** — nothing to install, no administrator rights, no virtual machine. Docker or Podman on the student's own laptop is an optional faster loop | CI, optionally student | E8 |
| **Nextflow** | Runs the analysis end to end as a workflow: resumable, parallel, provenance-recording | Command line, on the student's laptop — the course data is small enough that this is the whole story. Installed in its **own** conda environment — `conda create -n nextflow -c bioconda nextflow`, which brings its own Java — or `module load Nextflow` on sciCORE. Deliberately **not** in the project's `environment.yml`: see below | Student | E9 |
| **cProfile** + **snakeviz** | Finds where the time actually goes, before optimizing anything | Command line, locally | Student | E10 |
| **pyproject.toml** + **pip** | Makes the project installable rather than a loose pile of scripts | `pip install -e .` locally | Student | E11 |
| **Zenodo** | Archives the released version and mints a DOI so the software can be cited | Web, linked to the GitHub repository | Student | E11 |
| **AI coding assistant** (any) | Generating and explaining code — under the course rule that nothing enters the project without a paired correctness check | Editor plug-in or web; every significant use is recorded in the student's own `ai_log/` file | Student | — |

## Scientific libraries

Not software-engineering tools, but the project needs them: **NumPy**, **SciPy**
(`scipy.optimize.nnls`), **pandas**, **scikit-learn** (k-means, adjusted Rand index) and
**matplotlib**.

## Optional, introduced only if a group is ready for it

| Tool | Purpose |
|---|---|
| **mypy** | Checks the type hints the code already carries |
| **pytest-cov** | Reports which lines the tests actually exercise |
| **Hypothesis** | Property-based testing: generates inputs to attack an invariant |
| **pre-commit** | Runs the formatter and linter automatically before each commit |

## What hardware this course needs: a laptop

Every part of this course runs on a student laptop. Measured on the reference dataset — 160 x 160
squares, 40 genes, 3 cell types, **4.1 MB on disk**:

| | |
|---|---|
| One full analysis run (load, bin to 16 µm, 400 NNLS solves, k-means) | **≈ 0.2 s** |
| Peak memory for that run | **≈ 160 MB** |
| The Week 12 sweep (3 seeds x 2 bin sizes) | seconds, not minutes |
| Container image, built once | 1–2 GB — **on GitHub's machines**, not the student's |
| Nextflow `work/` directory | tens of MB at this scale |

The compute is negligible. The container image is built on GitHub's machines rather than on the
student's, so **the 1–2 GB is GitHub's disk, not theirs** — a laptop needs only Python, git, conda and
a browser. No part of the course needs a compute cluster, and students should not be sent looking for
one: the datasets are deliberately small so that everything fits in a session and on a laptop, and the
one genuinely heavy step happens somewhere else.

## Tools that run the project are not project dependencies

`environment.yml` lists what the project **imports**. It does not list Nextflow, Docker, Podman or
Apptainer, and that is deliberate: from Week 11 the environment file is built *inside* the container
image, and from Week 12 it is installed by CI on every push. A workflow engine listed there would be
installed into the image it is supposed to launch, and a container runtime cannot be installed inside
a container at all.

So the four tools that *drive* a run are installed separately, once:

| Tool | How | When |
|---|---|---|
| A container runtime | **Not required.** The image is built and run by GitHub Actions, using the workflow in `pipeline_pack/ci/build-image.yml`. Optional locally: Docker Desktop or Podman Desktop on macOS/Windows (both run a small Linux VM and need administrator rights), or `podman` / Docker Engine on Linux | Week 11, optional |
| Apptainer | Not needed, not installed, not used in this course. Mentioned once in Week 11 so students know their image is not a dead end on an HPC system, where it is provided by `module load` | never |
| Nextflow | `conda create -n nextflow -c bioconda nextflow` (brings its own JDK), or `module load Nextflow` | Week 12 |
| GitHub Actions | nothing to install — it runs on GitHub's machines | Week 12 |

Activating a separate `nextflow` environment to launch a pipeline, which then runs each task in your
project's container, is the normal arrangement rather than a workaround.

## What gets installed when

Four things are needed to start: **Python, git, an environment manager and JupyterLab** — the
last because the Week 1 notebook has to run before an environment file exists.

**Which conda, specifically.** Students install **Miniforge** from
<https://conda-forge.org/download/>, and Week 1 tells them so by name. This is not a preference
between equivalent options. Miniforge unpacks into the home directory and **needs no administrator
rights** — the condition that makes the rest of this document's no-root guarantee true on a managed
university laptop — and it defaults to the conda-forge channel, where the scientific Python stack
lives. **Anaconda Distribution**, which is what a search for "install conda" tends to surface, is
several gigabytes, frequently does prompt for administrator rights, and carries licence conditions
for institutional use. A student who installs the wrong one hits an admin prompt in Week 1 and
concludes the course is not runnable on their machine, which is a bad first hour and an avoidable
one. Python arrives *with* conda, so it is not a separate installation.

From Week 2
everything arrives through the committed `environment.yml`, which already lists `pytest`,
`ruff` and `jupyterlab`, so no package is installed by hand again. Tools that need more than a
package — containers, Nextflow, CI — are set up where their requirement first applies (the
`Req` column above),
so that nobody spends the first week fighting installations for tools they will not touch
for two months.
