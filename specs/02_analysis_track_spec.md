# Project Specification — Analysis Track

**Project:** `spatial-decode` — deconvolution & spatial-domain detection
**Track:** Analysis
**Deliverable:** a well-organized, tested, reproducible Python package that reads a
dataset conforming to the [Data Contract](00_data_contract.md), infers structure, and
**scores itself against the ground truth**.

---

## 1. One-sentence description

Build a program that takes synthetic spatial-transcriptomics data (2 µm square counts +
coordinates + a single-cell reference), bins it, and (a) estimates the **cell-type
composition** of each bin (*deconvolution*) and (b) partitions the tissue into **spatial domains** (*domain
detection*), then measures how close it got to the simulator's truth.

## 2. Why this project matters

Deconvolution and spatial-domain detection are two of the most-published problems in
spatial omics — and here, unusually, you have the answer key, so the lesson of this track is
that **"how do I know my analysis is correct?" can be answered with a number.**

## 3. Methods

The algorithmic core here is deliberately small — a few dozen lines resting on
`scipy` and `scikit-learn`. That is a design decision, not an oversight: this course is
about building the software well, and a compact core leaves room for the engineering.
Where the difficulty actually lies is in getting three things right that are easy to get
subtly wrong. They are marked ⚠ below, and each has a check attached in §6.

### 3.1 Load and validate
Read the dataset and run `validate_dataset()` (Data Contract §7) on it before trusting it.
Refuse to run on a dataset that fails validation, loudly.

### 3.1b Bin
The dataset arrives at the instrument's 2 µm resolution, which is far too sparse to analyze
directly. Sum the squares into bins of your chosen `bin_size_um` — a block of `k × k`
squares, where `k = bin_size_um / square_size_um`. Everything downstream works on bins.

Bin size is a parameter, not a constant: you must be able to run the whole analysis at 8 µm
and at 16 µm without editing code, because comparing them is part of the benchmark. Record
the value you used in `run_metadata.json`.

### 3.2 Estimate cell-type signatures
From `reference/` — **not** from `ground_truth/`. For each cell type, average the
reference cells of that type to get a mean expression profile. Stack them into a
signature matrix `S` with genes as rows and cell types as columns.

Because the reference is a finite sample, `S` is an *estimate*. How good it is depends on
how many reference cells you were given — which is one of the difficulty knobs.

### 3.3 Deconvolution — per-bin composition
For each bin with count vector `y`, solve for non-negative weights `w`:

```
minimize || y - S w ||²   subject to   w ≥ 0        # scipy.optimize.nnls
```

⚠ **Work in linear count space.** A bin's counts are the *sum* of the transcripts of the
cells overlapping it, so the mixing is linear in counts. Log-transforming first (the reflex
from differential-expression work) breaks that linearity and biases the fit. Normalize for
depth if you wish, but do not log.

⚠ **Know what units your weights are in.** The ground truth records **transcript counts**
per cell type (Data Contract §3.7), so the quantity to compare against is a fraction of
transcripts. Whether your weights are already in those units depends on how you scaled `S`:

- If you **normalize the columns** of `S` to sum to 1 — that is, treat each signature as a
  relative expression profile — then the fitted weights are the **transcripts** contributed
  by each type, and `w / w.sum()` is exactly the quantity the ground truth records. This is
  the recommended convention, and it needs no conversion.
- If instead `S` holds the **raw mean counts per cell** of each type, the weights come out
  in units of *cells*, and `w / w.sum()` is a cell fraction — a different number, because
  cell types differ several-fold in RNA content.

Write down which convention you chose, and let the known-answer test in §6 hold you to it.
Getting this wrong produces a confident, plausible, wrong answer: with two types present in
equal transcript amounts but differing three-fold in RNA content, the two conventions
disagree by a factor of three.

### 3.4 Spatial-domain detection
Domains are regions with a characteristic cell-type mixture, so the natural pipeline runs
*after* deconvolution rather than in parallel with it:

1. take each bin's estimated composition vector (from §3.3);
2. ⚠ **smooth spatially** — replace each bin's vector by an average over itself and its
   neighboring bins, so that neighbors are encouraged to agree. On a regular grid this is
   simply a moving average over a (2k+1) × (2k+1) window;
3. cluster the smoothed vectors into `K` domains (`KMeans` is fine to start).

Report both the smoothed and unsmoothed clustering. Showing that smoothing improves ARI is
the point: it demonstrates that using spatial information helps, which is the premise of
spatial methods. Note that too much smoothing erases small regions, so the neighborhood
size is a parameter with a genuine optimum. Advanced: a Potts/HMRF model instead of
smooth-then-cluster.

### 3.5 Scoring
Compute per-bin RMSE and Jensen–Shannon divergence for composition, and ARI for domains,
against `ground_truth/` (Data Contract §5). Note the two directions: the truth is
*aggregated up* to your bins for composition (summing counts, then dividing), while your
domain labels are *broadcast down* to the 2 µm squares for ARI. Write the scoring yourself
rather than importing it — it is short, and you should know exactly what your number means.

### 3.6 Reference modes (for testing and for the study)
Support three sources of `S`, because they answer different questions:

| Mode        | Where `S` comes from                    | What it is for |
|-------------|------------------------------------------|----------------|
| `oracle`    | the true programs (test/debug only)      | the known-answer test in §6 |
| `estimated` | averaged from `reference/` **(default)** | the honest evaluation |
| `mismatched`| reference perturbed, or a type withheld  | robustness — the realistic failure case |

`oracle` mode reads ground truth and therefore must be available **only** in tests, never
in a normal run.

## 4. Functional requirements

- **F1** Consume any contract-conforming dataset, binning it to a configurable
  `bin_size_um`; never read `ground_truth/` in inference code (only in scoring and tests).
- **F2** Produce `predicted_composition.csv` and `predicted_domains.csv` per the contract.
- **F3** Expose as parameters (per E7) at least: the reference mode, `K`, and the smoothing
  neighborhood size.
- **F4** Provide `score(prediction, ground_truth)` returning the contract metrics.
- **F5** Run the analyzer across the Simulation track's dataset family — including across
  bin sizes — and collect a scores table: a benchmark, as real methods papers do.

## 5. Engineering requirements

All of them, as specified in [Engineering Requirements](03_engineering_requirements.md).
The only track-specific note: the natural module split here is io, normalize, deconvolve,
cluster and score, and the package lives in `src/spatial_decode/`.

## 6. Correctness checks specific to this track

| Property to guarantee                 | Check type          | Example assertion |
|---------------------------------------|---------------------|-------------------|
| Only reads allowed files              | test                | inference code never opens `ground_truth/` |
| Fractions valid                       | property test       | outputs are ≥ 0 and sum to 1 per bin |
| **Oracle + high depth ⇒ near-exact**  | known-answer test   | with `oracle` signatures and very deep counts, per-bin RMSE < 0.01 |
| **Units: transcripts, not cells**     | known-answer test   | a bin built from equal transcript amounts of two types differing three-fold in RNA content comes back ≈ 0.5/0.5 |
| Recovers easy truth                   | golden test         | ARI > 0.8 on the "two clean domains" dataset |
| **Spatial smoothing helps**           | metamorphic test    | ARI(smoothed) ≥ ARI(unsmoothed) at a sensible neighborhood size |
| Degrades sensibly                     | metamorphic test    | score worsens as depth falls, and as signature similarity rises |
| **Bin size behaves as expected**      | metamorphic test    | true composition is purer at smaller bins, while estimates are noisier |
| **Binning is exact**                  | known-answer test   | four 8 µm bins sum exactly to their 16 µm bin, gene by gene |
| **Gene relabeling invariance**        | metamorphic test    | permuting the gene order in counts *and* reference leaves scores unchanged |
| Deterministic                         | reproducibility test| same seed ⇒ identical scores |
| Sanity vs. null                       | known-answer test   | beats both a shuffled-label and a uniform-composition baseline |

Two of these deserve emphasis. **Oracle + high depth ⇒ near-exact** is the strongest test
in the project: if you hand the analyzer the true signatures on essentially noiseless data
and it does *not* recover the composition almost perfectly, the bug is in your code, not in
the difficulty of the problem. It isolates implementation error from statistical limits,
and it is the check most likely to catch the log-space and units mistakes.

**Units** deserves its own known-answer test because the error is invisible by inspection
and can go in either direction depending on how you scaled `S` (§3.3). The mistake is
silent when all cell types happen to contain similar amounts of RNA — which is exactly why
the simulator is required to make types differ several-fold.

The remaining coupling checks exist only because a simulator supplies graded-difficulty
data with known answers.

## 7. Project milestones (aligned to the syllabus weeks)

These are the **science** milestones: what your program must be able to compute by the end of
each week. The engineering deliverables for the same weeks are in the weekly handouts, and each
handout restates the row below that applies to you. The two lists are not alternatives — the
engineering weeks are where this program gets built.

| Wk | Milestone |
|----|-----------|
| 1  | One-page spec + acceptance criteria (this doc, personalized) |
| 3  | Repo scaffold; load a sample dataset and print its shape (smoke test) |
| 4–5| Binning, signature estimation and a first NNLS solve, plus a first KMeans domain guess — all as pure functions (F1) |
| 7  | Robust loader + `validate_dataset()`; handle malformed data |
| 8–9| `score(prediction, ground_truth)` returning the contract metrics (F4), and a test suite incl. golden test + null-baseline test |
| 10 | Config/CLI; swap methods without editing code |
| 11 | Containerized; reproducible scores |
| 12 | Nextflow benchmark across the dataset family; scores table |
| 13 | Profile & speed up the deconvolution solve |
| 14 | Packaged, tagged v1.0, archived with a DOI |

## 8. Optional extensions, if you finish early

These move the project toward what the field actually uses (see the background primer, §7):

- **Replace least squares with a count likelihood.** Fit `w` by maximising a Poisson or
  negative-binomial likelihood instead of minimising squared error — this is the essential
  difference between our baseline and methods such as RCTD, stereoscope and cell2location, and it
  respects the mean–variance relationship of count data.
- **Uncertainty on the proportions**, e.g. by bootstrapping the reference cells: a composition of
  0.5 ± 0.05 and one of 0.5 ± 0.3 should not be reported the same way.
- **Spatially-aware clustering** that uses position inside the model rather than as a
  post-hoc smoother (the idea behind BayesSpace, STAGATE, GraphST).
- **Regularization** for near-collinear signatures, and marker-gene selection to improve
  conditioning.
- A small report generator plotting predicted vs. true maps side by side.

---

## Note on the two tracks working together

Early in the term you test against a **reference dataset** we provide. From Week 7 you
consume datasets produced by Simulation-track students, and in Week 12 you run the full
benchmark across their dataset family.
