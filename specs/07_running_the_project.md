---
title: "Running a project from GitHub — on a laptop, and on a cluster"
subtitle: "Programming for Life Sciences"
---

This document is for the person on the other end: someone who has a link to a repository produced in
this course and wants to run it. That person might be a classmate doing the clone-and-run test, a
tutor grading it, a colleague next year — or you, six months from now.

**Read it in two ways.** As a *user*, follow the section for the machine you are on. As an *author*,
use it as the shape your own README should have: if a step below has no answer in your repository,
that is a gap someone will hit.

Everything in Part 1 (laptop) is what the course requires. Part 2 (cluster) is not used in the
course at all — the datasets are deliberately small enough that a laptop is enough — and is here for
the day you move this work, or work like it, onto shared hardware.

## Table of Contents

* [Before you start](#before-you-start)
* [Part 1 — On a laptop](#part-1-on-a-laptop)
* [Part 2 — On a cluster](#part-2-on-a-cluster)
* [Did it work? Verifying the result](#did-it-work-verifying-the-result)
* [When it does not work](#when-it-does-not-work)

---

## Before you start

You need three things, and none of them requires administrator rights on the machine:

| | Laptop | Cluster |
|---|---|---|
| **git** | already installed on macOS and Linux; on Windows install Git for Windows | `module load git` if it is not already there |
| **conda** | Miniforge or Miniconda, installed in your home directory | usually `module load Miniconda3`, or install Miniforge in your home |
| **the data** | not in the repository — see below | the same, on the shared filesystem |

That last row is the one people trip over. **Data is never committed to git** (it is large, and often
not the author's to redistribute), so cloning gives you the program and not its input. A
well-formed project says in its README where the data comes from; for projects from this course it is
the reference dataset distributed with the course materials, or a dataset produced by a simulator
from the other track.

## Part 1 — On a laptop

### 1. Get the code

```bash
git clone https://github.com/<group>/<project>.git
cd <project>
```

Two alternatives, both fine:

* **A specific released version**, which is what you want if you are reproducing a result:
  `git clone --branch v1.0.0 https://github.com/<group>/<project>.git`
* **No git at all**: on the repository page, *Code → Download ZIP*, or download the archive from the
  project's Zenodo DOI. The DOI version is the better choice for reproducing published work, because
  it cannot change after the fact.

Check what you have: `git log --oneline -1` and `git describe --tags` tell you the commit and the
release. Write both down; you will want them when you report a result.

### 2. Build the environment

```bash
conda env create -f environment.yml
conda activate pls2026            # the name is the `name:` field of environment.yml
```

This installs the interpreter and every package the project needs, in an environment of its own. It
takes a few minutes the first time.

If the project also ships a `pyproject.toml`, install the package itself so that its command is
available from anywhere:

```bash
pip install .
```

After that, `<project-command> --help` works from any directory. Without it, run the program as
`python run.py` from the project root — both are normal.

### 3. Put the data where the project expects it

Read the README. Convention in this course:

```
data/raw/            input datasets, read-only, never modified in place
results/             everything the program writes — safe to delete and regenerate
```

Copy or symlink the dataset into `data/raw/`. Making it read-only is a cheap habit that prevents an
expensive accident:

```bash
chmod -R a-w data/raw
```

### 4. Check that it works before you trust it

```bash
python -m pytest -q
```

A green suite means the program does what its authors claimed on inputs they tested. It takes
seconds and it is the difference between "it ran" and "it worked".

### 5. Run it

```bash
python run.py --config config/default.yaml --data-dir data/raw --out-dir results
```

or, if you installed the package, the command from `pyproject.toml`:

```bash
<project-command> --config config/default.yaml --data-dir data/raw --out-dir results
```

`--help` lists every option. To change a scientific parameter, edit the config file — or override it
for one run on the command line, which is what the options are for.

### 6. Look at what came out

`results/` holds the outputs and, in a well-formed project, a `run_metadata.json` recording the
resolved configuration, the command line, the git commit and the seed. **That file is what makes a
result quotable**: without it you have numbers and no provenance.

### Optional: run it in the container instead

If the project publishes an image, you can skip the environment entirely — useful if the conda
environment will not build, or if you want the exact software the authors used:

```bash
docker pull ghcr.io/<group>/<project>:v1.0.0
docker run --rm \
    -v "$PWD/data:/data:ro" \
    -v "$PWD/results:/results" \
    -e OMP_NUM_THREADS=1 \
    ghcr.io/<group>/<project>:v1.0.0 --data-dir /data/raw --out-dir /results
```

`podman` works identically if you prefer it. Note the two `-v` mounts: the container has no access to
your files except what you hand it, and `:ro` keeps the input read-only. `OMP_NUM_THREADS=1` makes
the arithmetic reproducible to the last digit at some cost in speed.

### Optional: run the whole pipeline with Nextflow

If the project has a `main.nf`, one command runs everything end to end:

```bash
conda activate nextflow            # Nextflow lives in its own environment
nextflow run main.nf -profile conda --seeds 1,2,3 --bin_sizes 8,16
nextflow run main.nf -profile conda -resume     # re-runs only what changed
```

Use `-profile docker` instead if you have a container runtime. Outputs land in `results/`; the
`work/` directory is scratch and can be deleted with `nextflow clean -f`.

## Part 2 — On a cluster

Nothing in this course needs a cluster. This part is for later: a bigger dataset, a real parameter
sweep, or a machine that is not yours. The examples use **Slurm**, which is what most academic
clusters run, and **Apptainer**, which is the container runtime shared systems provide.

Site-specific details — module names, partition names, where scratch lives — differ everywhere. The
placeholders below are marked `<...>`; your cluster's own documentation is the authority.

### 1. Never compute on the login node

The machine you land on when you connect is shared by everyone and is for editing, submitting and
inspecting — not for running analyses. Everything below either submits a job or asks for an
interactive session on a compute node.

```bash
ssh <user>@<cluster>
srun --pty --time=01:00:00 --mem=4G --cpus-per-task=1 bash    # an interactive compute node
```

### 2. Get the code and the environment

```bash
module load git                       # if git is not already available
git clone --branch v1.0.0 https://github.com/<group>/<project>.git
cd <project>

module load <Miniconda-or-Miniforge>
conda env create -f environment.yml
conda activate pls2026
```

Two cluster-specific cautions. **Home directories are usually small** — conda environments are not,
so if there is a quota, point conda at a larger filesystem (`conda env create -p /<scratch>/<user>/envs/pls2026 -f environment.yml`).
And **do not build environments on the login node** if the site asks you not to; use the interactive
session above.

### 3. Where the data goes

Clusters have (at least) three filesystems, and using the wrong one is the most common way to make
everyone's day worse:

| | Use it for | Notes |
|---|---|---|
| home | code, small config | backed up, small quota |
| scratch / work | datasets, results, the Nextflow `work/` directory | large, fast, **not** backed up, often purged |
| shared project space | data several people use | ask your group where this is |

Put `data/` and `results/` on scratch and keep the repository in your home:

```bash
export PROJ=/<scratch>/<user>/<project>
mkdir -p $PROJ/data/raw $PROJ/results
```

### 4. Run it as a batch job

Write a submission script — this *is* the record of how the analysis ran, so commit it:

```bash
#!/bin/bash
#SBATCH --job-name=spatial-decode
#SBATCH --time=01:00:00
#SBATCH --mem=8G
#SBATCH --cpus-per-task=4
#SBATCH --output=logs/%x-%j.out        # %x job name, %j job id
#SBATCH --error=logs/%x-%j.err

set -euo pipefail                       # stop at the first failure, not the last

module load <Miniconda-or-Miniforge>
conda activate pls2026

export OMP_NUM_THREADS=$SLURM_CPUS_PER_TASK   # match the threads to what you asked for

python run.py --config config/default.yaml \
              --data-dir "$PROJ/data/raw" \
              --out-dir  "$PROJ/results"
```

```bash
mkdir -p logs
sbatch run_analysis.sbatch
squeue --me                 # is it queued or running?
sacct -j <jobid> --format=JobID,State,Elapsed,MaxRSS   # what did it actually use?
```

That last command is worth the habit: `MaxRSS` tells you the memory the job really needed, so the
next `--mem` is a measurement rather than a guess.

**Ask for what you need, not for the maximum.** A job asking for 64 GB and four hours waits far longer
in the queue than one asking for 8 GB and one hour, and on this project's scale the small request is
the honest one.

### 5. Using the container on a cluster

Docker is not available on shared systems — its daemon runs as root — so clusters provide
**Apptainer**, which runs as you. It consumes the same image:

```bash
module load Apptainer
apptainer pull project.sif docker://ghcr.io/<group>/<project>:v1.0.0

apptainer run \
    --containall \
    --bind "$PROJ/data:/data:ro" \
    --bind "$PROJ/results:/results" \
    --env OMP_NUM_THREADS=$SLURM_CPUS_PER_TASK \
    project.sif --data-dir /data/raw --out-dir /results
```

`.sif` is a single file: copy it, checksum it, archive it. Two flags matter. `--bind` is the same idea
as Docker's `-v`. `--containall` stops Apptainer from mounting your home directory by default — worth
using, because a run that quietly depends on something in your home is exactly what the container was
supposed to prevent.

### 6. Nextflow on a cluster

Nextflow submits each task as its own Slurm job, so you do not write a submission script at all —
you add a profile:

```groovy
// in nextflow.config
profiles {
    slurm {
        process.executor = 'slurm'
        process.queue    = '<partition>'
        process.cpus     = 1
        process.memory   = '4 GB'
        process.time     = '1h'
        apptainer.enabled    = true
        apptainer.autoMounts = true
    }
}
```

```bash
module load Nextflow Apptainer
nextflow run main.nf -profile slurm -resume -work-dir /<scratch>/<user>/work
```

Run the `nextflow` command itself inside a long-lived session (`tmux`, `screen`, or a small batch job)
— it must stay alive to shepherd the tasks. Keep `-work-dir` on scratch: it grows quickly, and it is
what `-resume` reads.

## Did it work? Verifying the result

Running to completion is not the same as being right. Three checks, in increasing strength:

1. **The suite passes** — `python -m pytest -q`.
2. **The outputs match the ones the authors published**, if they published any:
   `sha256sum results/*.csv` and compare. Expect exact agreement if you set `OMP_NUM_THREADS=1` on
   both sides, and agreement to a few decimal places otherwise — floating-point addition is not
   associative, so a different thread count changes the last digits.
3. **`run_metadata.json` says what you think it says**: the commit, the config and the seed you meant
   to use.

If the numbers differ beyond that, the difference is a finding. Check the seed, the config and the
input checksums before concluding anything about the code.

## When it does not work

| What you see | Likely cause | What to do |
|---|---|---|
| `ModuleNotFoundError: No module named 'src'` | running from the wrong directory, or the package is not installed | run from the project root, or `pip install .` |
| `conda env create` fails to solve | a pin that is not available for your platform | try `conda env create --file environment.yml --platform osx-64`, or use the container |
| `FileNotFoundError: data/raw/counts.csv` | the data is not there — it is not in the repository | read the README for where to get it |
| the tests pass but the analysis crashes | the input does not conform | if the project has a validator, run it; the error should name the file and the value |
| results differ in the last digits | thread count, i.e. the order of floating-point additions | set `OMP_NUM_THREADS=1` on both sides and compare again |
| results differ completely | different seed, different config, or different input | compare the two `run_metadata.json` files first |
| on a cluster: `Killed` with no message | the job exceeded its memory | `sacct -j <jobid> --format=MaxRSS`, then raise `--mem` |
| on a cluster: job never starts | the request is larger than the queue will schedule soon | ask for less time and less memory |

And the general rule, from the course: **if you cannot get it running from the README, that is a
defect in the project, not in you.** Open an issue on the repository saying what you ran and what you
got. For an author, that issue is the most useful thing a user can send.
