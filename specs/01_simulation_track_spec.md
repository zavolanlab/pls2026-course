# Project Specification — Simulation Track

**Project:** `tissue-sim` — a simulator of a spatial transcriptomics experiment
**Track:** Simulation
**Deliverable:** a well-organized, tested, reproducible Python package that emits datasets
conforming to the [Data Contract](00_data_contract.md).

---

## 1. One-sentence description

Build a program that simulates a 2-D tissue of cells organized into spatial domains, each
cell expressing genes stochastically according to its type, "measures" it the way a Visium
HD experiment does, and writes out the resulting binned data **together with the ground
truth** needed to grade any analysis of it.

## 2. Why this project matters

Your simulator is the instrument that makes the Analysis track's correctness checks
possible: if your ground truth is wrong, every conclusion drawn from it is wrong. Hence the
lesson of this track — **the data-generating code deserves the same rigor as the analysis
code.**

## 3. Scientific model

You will implement this in increasing sophistication over the term.

1. **Tissue geometry.** Place cells in a 2-D field of a given size in µm. Each cell has a
   center and a radius (a few µm), and cells should not overlap.

2. **Spatial domains.** Partition the field into `K` contiguous domains. Start with simple
   geometric regions — a wavy boundary, a round lesion — since the domains only need to be
   contiguous and recognizable.

3. **Cell types.** Assign each cell a type, with type frequencies depending on its domain
   (e.g. domain 1 is 80% type A, domain 2 is 75% type B). This is what makes domains
   detectable from composition.

4. **Expression programs.** Each cell type `t` has a probability distribution `p_t` over
   the `G` genes, with a handful of **marker genes** elevated. Two properties are
   deliberate difficulty knobs:
   - **signature similarity** — a parameter controlling how correlated two types' programs
     are. It must span the range from clearly distinct to nearly identical (primer §8).
   - **RNA content per type** — types must differ several-fold, so that transcript
     fractions and cell fractions do not coincide.

5. **Transcripts in space.** For each cell, draw a total number of captured transcripts
   (Poisson around a per-type mean), then draw each transcript's gene from `p_t` and give
   it a position inside the cell's disk. Working at the level of individual transcripts is
   what makes the binning step exact and the ground truth unambiguous.

6. **Measurement.** Assign each transcript to the 2 µm square containing it. That square
   grid *is* the output: you do not bin. A square's counts are the transcripts inside it,
   and the ground truth records, per square, **how many of those transcripts came from each
   cell type** — counts, not fractions, so that a consumer can aggregate them to any bin
   size (Data Contract §3.7).

7. **Reference experiment.** Independently sample a set of labeled whole cells (≥ ~50 per
   type) from the same programs and write them to `reference/`. This is the Analysis
   track's only legitimate route to cell-type signatures — without it the problem as posed
   is unsolvable. These cells must **not** be the cells used to build the tissue.

All randomness is driven by a single **seed**, recorded in `params.json`.

## 4. Functional requirements

- **F1** Generate a conforming dataset directory (Data Contract §2) from a config,
  including `reference/` and transcript-fraction ground truth.
- **F2** Expose as parameters (per E7) at least: field size, cell density, cell radius,
  `G`, `K`, the cell types and their programs, **signature similarity**, **RNA content per
  type**, sequencing depth, reference size, and `square_size_um`.
- **F3** Emit correct, internally consistent **ground truth**: fractions sum to 1, domains
  contiguous, labels and ids matching across files.
- **F4** Provide `validate_dataset()` (Data Contract §7) and call it on its own output
  before a run counts as successful.
- **F5** Support a parameter sweep over the knobs in F2, producing a family of datasets.

## 5. Engineering requirements

All of them, as specified in [Engineering Requirements](03_engineering_requirements.md).
The only track-specific note: the natural module split here is geometry, cell types,
expression, binning and I/O, and the package lives in `src/tissue_sim/`.

## 6. Correctness checks specific to this track

| Property to guarantee           | Check type            | Example assertion |
|---------------------------------|-----------------------|-------------------|
| Output conforms to contract     | schema / smoke test   | `validate_dataset()` passes on the written directory |
| Determinism                     | reproducibility test  | two runs, same seed ⇒ identical files |
| Fractions well-formed           | property test         | every bin's fractions sum to 1 ± 1e-3 |
| Grid is complete                | property test         | every (row, col) appears exactly once; µm coordinates match the indices |
| **Aggregation is exact**        | known-answer test     | binning your own output to 8 µm and 16 µm, four 8 µm bins sum exactly to their 16 µm bin, gene by gene |
| Conservation                    | property test         | the total counts over all squares equal the number of simulated transcripts inside the field |
| Ground truth matches the counts | property test         | each square's per-type transcript counts sum to its total in `counts.csv` |
| Markers actually mark           | known-answer test     | each type's marker gene has its highest relative expression in that type |
| Domains are contiguous          | property test         | each domain forms a single connected region |
| Reference is independent        | property test         | no cell used in the tissue appears in `reference/` |
| Reference recovers the programs | metamorphic test      | signatures estimated from `reference/` approach the true `p_t` as reference size grows |
| Similarity knob does something  | metamorphic test      | raising the similarity parameter raises the correlation between signature columns |
| Separation ⇒ recoverability     | end-to-end test       | a reference analyzer recovers domains at ARI > 0.8 on easy settings |

Two of these deserve emphasis. **Aggregation is exact** is the strongest check in the
project: it has no tolerance parameter, it comes free from choosing a real platform's
geometry, and it fails loudly if your binning arithmetic is off by one. **Separation ⇒
recoverability** is the coupling check: your simulator is good if a reasonable analyzer can
recover the truth when the problem is easy, and degrades gracefully as you increase
difficulty.

## 7. Project milestones (aligned to the syllabus weeks)

These are the **science** milestones: what your program must be able to compute by the end of
each week. The engineering deliverables for the same weeks are in the weekly handouts, and each
handout restates the row below that applies to you. The two lists are not alternatives — the
engineering weeks are where this program gets built.

| Wk | Milestone |
|----|-----------|
| 1  | One-page spec + acceptance criteria (this document, personalized) |
| 3  | Repo scaffold; hard-coded 2-type, 2-domain toy that places cells and writes *some* files |
| 4–5| Refactor into modules; cell placement, gene expression and aggregation to squares as pure functions (F1) |
| 7  | Full contract-conforming output + `validate_dataset()` |
| 8–9| Test suite including determinism, aggregation and known-answer tests |
| 10 | Config and CLI; all magic numbers removed |
| 11 | Containerized; reproducible from the seed |
| 12 | Nextflow parameter sweep producing a family of datasets |
| 13 | Profile and speed up transcript generation and binning |
| 14 | Packaged, tagged v1.0, archived with a DOI |

## 8. Optional extensions, if you finish early

None of the following is required. Each makes the simulated data more like real data in one
specific way, and each is a self-contained addition once the core simulator works. Pick one
that interests you rather than attempting several.

- **Over-dispersed counts.** Real count data varies more between cells than a Poisson
  distribution allows. Drawing counts from a negative binomial instead adds a
  dispersion parameter and makes the data harder — and more realistic — for an analyzer
  that implicitly assumes Poisson noise.

- **More realistic domain shapes.** Instead of geometric regions, generate domains from a
  smooth random field, which produces irregular, biologically plausible boundaries and
  makes domain detection harder in a controlled way.

- **Diffusion during capture.** In the real assay a transcript can drift slightly before it
  binds the slide, so it may be recorded in a neighboring square. Adding a small random
  displacement to each transcript's position blurs the boundaries between bins and lets you
  ask how much that blurring costs the analysis.

- **Batch effects.** Generate two "samples" whose expression programs are slightly shifted,
  as happens between experiments, then check whether an analyzer trained on the reference
  from one still performs on the other.

If you attempt one of these, treat it as you would any other feature: it goes behind a
configuration switch, defaults to off, and comes with its own test.
