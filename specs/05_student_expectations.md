---
title: "What is expected of you, beyond writing code"
subtitle: "Programming for Life Sciences"
---

Most of what this course asks of you is not typing code. It is deciding what "correct"
means, writing things down so others can use them, working with other people through
shared tools, and running your work on machines that are not your laptop.

This document has two parts: **what you should be able to do** at the end of each week, and
**what you actually have to do on the platforms** — GitHub and the rest — to get there.
Which tools these are and why is in [the toolchain document](04_toolchain.md); the practices
they serve are in [engineering requirements](03_engineering_requirements.md).

---

# Part 1 — Learning goals, week by week

Each entry states what you should be able to *do*, not what you will have been shown.

| Wk | By the end of the week you can… |
|----|--------------------------------|
| 1 | Say what makes code worth keeping, in terms of your own research. Write an acceptance criterion that a machine could decide. Name the kind of check that enforces it. Distinguish *verification* (does the code do what I specified?) from *validation* (is what I specified a reasonable model?). State the course rule for AI and why it exists. |
| 2 | Explain what version control gives you that copying folders does not. Write a commit message that says *why*. Reconstruct a working environment on another machine from a file in the repository. |
| 3 | Justify a project layout to someone else: where code, data, results and tests live, and why raw data is read-only. Recognize what must never be committed, and say why. |
| 4 | Take a working script and decompose it into functions with single responsibilities and no hidden state. Judge whether a piece of code is modular, rather than guessing. |
| 5 | Read code you did not write and form a view on it. Give review that is specific and useful, and receive it without defending. Say what a linter can and cannot tell you. |
| 6 | Write documentation aimed at a stranger rather than at yourself. Test a README the only way that works — by watching someone else follow it. |
| 7 | Explain what a data contract is and why two independent programs need one. Validate input before trusting it, and fail in a way that tells the user what is wrong. |
| 8 | Choose the appropriate kind of check for a given claim, from the vocabulary you met in Week 1. Write a known-answer test. Judge whether a test is worth its maintenance cost. |
| 9 | Read a traceback and act on it. Use a debugger instead of scattering print statements. Turn every bug you fix into a test that would have caught it. |
| 10 | Separate parameters from logic so that behaviour changes without editing source. Design a command-line interface someone else can use without reading your code. |
| 11 | Say precisely what "reproducible" means and what a container does and does not guarantee. Build an image and run your analysis inside it. Explain why a shared multi-user system cannot run Docker. |
| 12 | Explain what a workflow manager buys you over a shell script. Run your analysis end to end from one command. Read a CI result and act on a failure. Review a pull request against a shared artifact and argue for or against a change. |
| 13 | Measure before optimizing, and say where the time actually went. Demonstrate — not assert — that an optimization left the results unchanged. |
| 14 | Package your project so it installs. Choose a license and say what it permits. Make your software citable, and explain what a DOI guarantees. Look at your own repository as a stranger would. |

**Running through all fourteen weeks**, you are also expected to become able to: use an AI
assistant as a tool whose output you verify rather than trust; work in a group without
breaking each other's code; and, when something does not work, produce a question that
contains enough information for someone else to answer it.

---

# Part 2 — Mechanics: what you do outside your own editor

## First-time setup (Weeks 1–2, once)

1. Create a **GitHub account** if you do not have one, and tell us the username.
2. One member of your group opens the course template repository and clicks **Use this
   template → Create a new repository**; the others are added under *Settings → Collaborators*.
   You now share one repository. (This is not a fork: your repository is independent of the
   template, which is what you want — pull requests stay inside your group.)
3. **Check the *Actions* tab.** A repository created from a template runs workflows normally,
   but look once before Week 11 depends on it: if the tab offers to enable workflows, click it.
4. Turn on **branch protection** for `main`: require one approving review before merge.
   You are asking the platform to enforce a rule you would otherwise forget.
5. **All three of you clone the repository** and get one push to work. GitHub will not accept
   your account password from the command line, so set up an SSH key or a personal access
   token first — both are written out in the [git reference](06_git_reference.md), §1.
6. **Keep the repository public.** From Week 5 other groups read your code, and from Week 8 they
   clone it and run your program. A private repository silently breaks that exchange in both
   directions.
7. Install the local toolchain (see the toolchain document) and run `python check_setup.py`.

## The weekly rhythm

**Before each session** you read the handout and work the notebook. Both are on ADAM; you
do not get them from git.

**During the week**, the loop is always the same:

- `git pull` on `main` first, to collect what your teammates have merged;
- create a **branch** for what you are about to do;
- commit as you go, with messages that explain *why*;
- push (`git push -u origin <branch>` the first time), and open a **pull request** when it is ready;
- **request review from a teammate** — never merge your own work;
- fix whatever CI reports, then merge.

The rule is simple: *nothing reaches `main` without another person and a green tick.*

**Reviewing** is not optional and not a formality. When a teammate asks, read the change,
run it if you can, and leave comments that say what you would do differently and why.
Approving something you have not read is the one thing that will genuinely annoy us.

## Interactions that happen a few times

| When | What you do | Where |
|---|---|---|
| Weeks 5, 12 | Review the code of a **different group**, by opening issues or a pull request on their repository | Their GitHub repo |
| Week 7 | Validate the six datasets in `broken_datasets/`, distributed on ADAM | Your code |
| Week 8 onward | Clone another group's repository on the **other** track, run their program to produce a dataset, and validate it. Report what you find as issues on their repository | Their repo, your machine |
| Week 12 | Propose a change to the shared **Data Contract** as a pull request, reviewed by a student from each track | The **course specifications repository** — a separate, small repository holding only the specification documents. Its URL is on ADAM. Not your project repository |
| Week 12 | Add the CI workflow file and respond to what it reports | Your repo, *Actions* tab |
| Week 14 | Tag a **release**, connect the repository to **Zenodo**, obtain a **DOI** | GitHub + Zenodo |

**Datasets are not exchanged through git.** Data is never committed (E2), so there is nothing to
download from another group's repository. What you clone is their *program*, and you run it to
produce the dataset yourself. That is the whole point of everything since Week 2: their
repository is supposed to contain enough for a stranger to reproduce their output, and you are
the stranger. If you cannot get their program to run, that is a finding, and it belongs in an
issue on their repository.

Two platform behaviours that will confuse you if nobody warns you. A pull request opened
*from a fork of someone else's repository* needs a maintainer to approve the CI run before it executes — so expect your
cross-group review to sit there until someone clicks. And Zenodo only mints a DOI for a
repository you have enabled *before* you create the release, so do it in that order.

## What you hand in, and how

There is no submission portal. **Your repository is the submission.** We look at it directly,
at the state it is in on the deadline. Consequences worth internalising:

- work that is not pushed does not exist;
- history matters — a single commit at the end tells us you did not work the way we asked;
- your **AI log is individual** — `ai_log/<your-github-username>.md` — one file per person, even
  though the repository is shared, so that nobody has to merge anybody else's notes;
- tell us your repository URL once, in Week 2, and never again.

## Asking for help

When something does not work, we expect a question that someone could actually answer:
what you were trying to do, what you ran, what happened, what you expected, and what you
have already tried. A link to the failing CI run or a copy of the traceback is worth more
than a paragraph of description. This is not bureaucracy — constructing that question is
the skill, and it is why it is on this list.
