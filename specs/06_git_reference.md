---
title: "Git and GitHub — the commands you actually need"
subtitle: "Programming for Life Sciences · keep this open all term"
---

Everything on this page is something you will do more than once. It is not a git tutorial: the
concepts are in the Week 2 handout and notebook. This is the sheet you keep next to the keyboard.

Two conventions below: `<...>` is something you replace, and `main` is the branch nobody commits to
directly.

---

## 1. Once, at the start: getting the repository onto your laptop

Your group has **one** repository — created from the course template with *Use this template*,
owned by one of you, with the other two added as collaborators (see the student expectations document, §First-time setup). All
three of you then do the same thing: **clone it.**

```bash
git clone <the URL from the green "Code" button on GitHub>
cd <repository-name>
```

Cloning gives you a full copy of the history, plus a bookmark called **`origin`** pointing at the
copy on GitHub. That name is not special to git — it is just the conventional name for "where I
cloned this from". You can see it:

```bash
git remote -v            # origin  git@github.com:<owner>/<repo>.git (fetch/push)
```

**Do not use *Use this template* three times, do not fork your group's repository, and do not
download a ZIP.** Each of those gives you a repository your teammates cannot push to, which produces
the most tangled situation we see all term. One repository is created; all three of you clone it.

### Authenticating: two ways, pick one

GitHub will not accept your account password from the command line. You need one of these, and it
takes five minutes once.

**SSH key** — no expiry, nothing to retype, and the same key works for every repository.

```bash
ssh-keygen -t ed25519 -C "your.name@unibas.ch"     # press Enter at each prompt
cat ~/.ssh/id_ed25519.pub                          # copy this whole line
# GitHub → Settings → SSH and GPG keys → New SSH key → paste → Add
ssh -T git@github.com                              # should greet you by username
```

Then clone with the **SSH** URL: `git@github.com:<owner>/<repo>.git`.

**First, the reply that looks like a failure and is not.** A successful `ssh -T git@github.com`
answers:

```
Hi <your-username>! You've successfully authenticated, but GitHub does not provide shell access.
```

That is the correct output, in full. GitHub has no shell to give you; the greeting by name is the
entire point of the test. If you see your own username there, this step is done.

**And four ways it goes wrong.** Every one of these has been hit by someone setting this up:

| What you see | What it means | What to do |
|---|---|---|
| `git@github.com: Permission denied (publickey)` | GitHub was offered no key it recognises | check the public key really was pasted into *Settings → SSH and GPG keys* — the whole line, starting `ssh-ed25519`, with nothing lost to a line break |
| `Error loading key "….pub": invalid format` | you gave `ssh-add` the **public** half | `ssh-add ~/.ssh/id_ed25519` — the private key, no `.pub`. The two files are a pair; the one *without* the extension is the one that proves who you are, and it never leaves your laptop |
| it greets you, but as somebody else | you have more than one key and the wrong one was offered first | the `~/.ssh/config` block below |
| it worked yesterday, not today | on some systems the agent forgets keys when you log out | `ssh-add ~/.ssh/id_ed25519` again, or use the config block, which makes it stick |

If you have more than one key — a second GitHub account, a key for the university cluster, one you
made last year and forgot — ssh offers them in an order of its own choosing and GitHub accepts the
first that works, which may not be the one you meant. Say which key belongs to GitHub, once, in
`~/.ssh/config` (create the file if it does not exist):

```
Host github.com
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
```

`IdentitiesOnly yes` is the line that does the work: without it, ssh still offers everything it can
find and you are back to guessing.

**Personal access token over HTTPS** — better if SSH is blocked on your network, or you are on a
machine where you would rather not leave a key.

```
GitHub → Settings → Developer settings → Personal access tokens → Fine-grained tokens
→ generate one with Contents: read and write on your repository, and an expiry date
```

Clone with the **HTTPS** URL, and when git asks for a password, paste the **token**, not your
account password. Store it so you are not pasting it every time:

```bash
git config --global credential.helper store      # or: osxkeychain on macOS, manager on Windows
```

Tokens expire. When a push suddenly starts failing months in, this is usually why.

## 2. Every time you do a piece of work

```bash
git switch main                     # start from main
git pull                            # get your teammates' merged work
git switch -c <short-branch-name>   # create a branch and move onto it

# ... edit, then:
git add <the files that belong together>
git commit -m "Why this change, not what the diff already shows"

git push -u origin <short-branch-name>
```

The `-u` on the **first** push of a branch tells git that this local branch belongs with that
branch on GitHub; afterwards plain `git push` is enough. If you forget it, git tells you exactly
what to type.

Then, on GitHub: **open a pull request**, describe what and why, request a review from a teammate,
address the comments, and merge. Nothing reaches `main` without another person.

Two commands worth running constantly: `git status` (what is changed, staged, and where am I) and
`git log --oneline` (recent history).

## 3. Getting other people's work

```bash
git pull                            # fetch and merge, for the branch you are on
git fetch                           # fetch only, change nothing yet
git log --oneline origin/main       # what is on GitHub that you may not have
```

*"Your branch is behind `origin/main` by 3 commits"* means teammates have merged work you do not
have yet. `git pull` while on `main` fixes it. If you are on a feature branch and want their work:

```bash
git switch <your-branch>
git merge main                      # bring main's commits into your branch
```

## 4. Cloning another group's repository (from Week 5 on)

You will read, review, and eventually run other groups' projects. You do not need write access for
that — just clone:

```bash
git clone <their URL> ../their-project
cd ../their-project
conda env create -f environment.yml     # their environment, not yours
python -m pytest -q
```

Two obligations that come with this. **Keep your own repository public**, or the exchange cannot happen in
either direction. And when their program fails for you, **open an issue on their repository** with
the command you ran and the message you got — do not patch your copy and say nothing.

## 5. When something looks wrong

| What you see | What it means | What to do |
|---|---|---|
| `! [rejected] ... (fetch first)` | GitHub has commits you do not | `git pull`, resolve anything conflicting, push again |
| `Updates were rejected ... protected branch` | you are trying to push straight to `main` | make a branch and open a pull request; this is branch protection doing its job |
| `fatal: could not read Username` | authentication is not set up | §1 above: SSH key or token |
| `ERROR: Repository not found.` | see the note directly below — it is four different problems wearing one message | `git remote -v` first |
| `CONFLICT (content): Merge conflict in <file>` | two people changed the same lines | open the file, keep the right content, delete the `<<<<<<<` markers, `git add` it, `git commit` |
| `You are in 'detached HEAD' state` | you are on a commit rather than a branch | `git switch main` (or `git bisect reset`, if you were bisecting) |
| you committed a large data file | the history now carries it forever | tell us *before* you push; a fix after pushing means rewriting history for all three of you |
| you committed a password or token | treat it as public from that moment | revoke or regenerate the credential immediately, then remove it from the code |

### `ERROR: Repository not found.` — the misleading one

GitHub sends this both when a repository does not exist **and** when it exists but your account
cannot see it. That is deliberate: if the message distinguished the two, anyone could discover the
names of private repositories by guessing. The cost is that one message covers four situations, and
you have to tell them apart yourself. Start here:

```bash
git remote -v                       # what URL is git actually using?
ssh -T git@github.com               # which account is it presenting?
```

| Which it is | How you can tell | What to do |
|---|---|---|
| a typo in the URL | `git remote -v` shows a name that is not quite the repository's | `git remote set-url origin git@github.com:<owner>/<repo>.git` |
| you are not a collaborator | the repository exists — a teammate can open it, you cannot | whoever created it adds you: *Settings → Collaborators*. **The most common one in Week 2**, and it is not your mistake |
| ssh is presenting the wrong account | `ssh -T` greets a username that is not yours | the `~/.ssh/config` block in §1 |
| the repository was never created | nobody can open the URL | one of you creates it from the template — and only one |

Note that none of these is fixed by trying the push again.

```bash
git restore <file>                  # discard uncommitted changes to a file
git restore --staged <file>         # unstage, keep the edit
git commit --amend                  # fix the message of the commit you just made (before pushing)
git revert <commit>                 # a new commit that undoes an old one — safe after pushing
git stash / git stash pop           # park uncommitted work, get it back
```

The rule that keeps you out of trouble: **anything that rewrites history you have already pushed —
`--amend` on a pushed commit, `reset --hard`, force-push — needs a conversation with your two
teammates first.** Everything else is recoverable.

## 7. What never goes in

Data, results, figures, environments (`.conda/`, `venv/`), caches (`__pycache__/`,
`.pytest_cache/`), editor settings, and above all **secrets**. The template's `.gitignore` covers
the routine cases; the judgement is yours. Once a secret is pushed, treat it as public forever —
the history remembers, even after you delete the file.
