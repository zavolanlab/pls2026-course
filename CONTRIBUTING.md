# Proposing a change to the Data Contract

This repository holds one document: the **Data Contract** that connects the two project tracks. No
code, no data, no student projects, and none of the other course specifications — those are on
ADAM. In Week 12 each cross-track pair proposes one change to the contract here.

## What to do

The change is one file, so the web editor is the fastest route:

1. Open `00_data_contract.md` above.
2. Click the pencil icon, make your edit.
3. Choose **Create a new branch and start a pull request**.

GitHub creates the fork and the branch for you. If you prefer the command line:

```bash
gh repo fork zavolanlab/pls2026-course --clone
cd pls2026-course
git switch -c contract-<short-name-for-your-change>
# edit 00_data_contract.md, and nothing else
git commit -am "Contract: <the change, in a few words>"
git push -u origin contract-<short-name-for-your-change>
gh pr create --fill
```

**Your project repository is not involved.** A pull request proposes a diff: edit one file here, and
the proposal is one file, however large your own project has become.

Your pull request comes from a fork, so its checks will sit unstarted until one of us presses
**Approve and run workflows**. That is normal and does not mean anything is wrong; the review can
start immediately.

## What a good proposal says

Three things, and the pull-request template asks for all three:

* **What you want changed**, precisely — the section, and the wording you propose.
* **What breaks if it is not adopted.** A proposal without a concrete failure is a preference.
* **Who has to change what if it is adopted.** A contract change has a cost on both tracks, and
  naming that cost is what makes it a negotiation rather than a wish.

## What happens next

One student from each track reviews it. Merging is not the point — the conversation is. A proposal
that is argued well and not adopted has done its job.
