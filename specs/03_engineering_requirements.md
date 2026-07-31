# Engineering Requirements — common to both tracks

These requirements apply to **every** project in this course, whichever track you are on.
They are collected here so they exist in exactly one place; the track specifications list
only what is specific to their track and refer back to this document.

The week numbers indicate when each is introduced in the course; the requirement stands
from that point onward. The week-by-week themes themselves are in the syllabus.

---

## E1 — Version control (Week 2)

The project lives in a git repository from the first commit. Commits are small and their
messages say *why*, not *what*. The environment is captured in a file (`environment.yml` or
equivalent) so it can be rebuilt — and the file is verified by someone rebuilding it on
another machine, not by reading it. Work reaches `main` only through a pull request reviewed
by another member of the group; nobody commits to `main` directly.

## E2 — Project structure (Week 3)

A clear directory layout separating source, data, results, tests and documentation. Raw
data is read-only and never written to. Generated outputs are never committed.

## E3 — Modular code (Weeks 4–5)

Code is organized into importable modules with single-responsibility functions and no
reliance on global state. Formatting and linting are automated (`ruff`, `black` or
equivalent) and pass cleanly. Public functions carry type hints.

## E4 — Documentation (Week 6)

Every public function has a docstring. The README lets a stranger install the project and
run it end to end, without asking you anything.

## E5 — Input validation (Week 7)

The program validates its inputs before trusting them and fails loudly and specifically
when they are malformed. It never produces output from data it has not checked.

## E6 — Tests (Weeks 8–9)

A `pytest` suite covering the critical path, including at least one **known-answer test**.
Every bug that is fixed gains a regression test that would have caught it. Tests run fast
enough to be run often.

## E7 — Configuration and command line (Week 10)

No magic numbers anywhere in the source. Every parameter is set from a configuration file
or the command line, and the program exposes a usable CLI with `--help`.

## E8 — Reproducibility and containers (Week 11)

Randomness is driven by a recorded seed: the same seed and configuration produce the same
output. The project runs inside a container, so that "it works on my machine" is a
statement about a machine anyone can reconstruct.

## E9 — Workflow and continuous integration (Week 12)

The full analysis runs end to end from a single command via a Nextflow workflow. CI runs
the test suite on every push, so the review required since E1 is now accompanied by an
automatic check.

## E10 — Performance, sensibly (Week 13)

Profile before optimizing. Any optimization must leave the tests passing and produce output
equivalent to the version before it, demonstrated rather than asserted.

## E11 — Release (Week 14)

The project is installable, carries a license and a citation file, has a tagged release,
and is archived with a DOI.

---

## The rule that spans all of them

Nothing enters the project without a paired correctness check. Which check is appropriate
depends on what you are adding — the vocabulary of check types is in the Week 1 handout,
and the checks specific to your project are listed in your track specification.
