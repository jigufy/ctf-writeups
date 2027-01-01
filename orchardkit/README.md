---
layout: default
title: "Orchardkit — Git Forensics Writeup"
---

# Orchardkit — "A Release Token Was Committed Once" — Writeup

**Category:** Forensics / Git history
**Challenge claim:** *"A release token was committed once by mistake, but the
history has been tidied up and is now safe to share."*

## Summary

Provided with a `.zip` containing a small git repository (`orchardkit`), the
task was to check whether a previously-leaked secret was actually gone from
history, or only hidden from normal tooling. It turned out the team had used
`git replace` to swap out the offending commit for a sanitized one. `git
replace` only changes what commands *display* by default — it does not
delete the original object — so the real secret was still sitting in the
repo's loose objects and fully recoverable.

## 1. Initial look

Extracting the zip gave a normal-looking repo:

```
orchardkit/
  README.md
  RELEASE.md
  poll.py
  vent.py
  .gitignore
  .git/   (full git metadata, including loose objects under .git/objects/)
```

A forensic/binwalk-style scan of the zip mostly just enumerated the same
files already visible in a plain extraction — nothing hidden at the
container level. The interesting part was inside git itself.

## 2. Reading the log

```
git log --all --oneline --graph --decorate
```

showed something unusual: two sibling commits with the *same* message
("Add release settings"), one marked `(replaced)`:

```
* c37c566 (HEAD -> main) Document release process
* b72c233 Lower vent limit
* 6ecd3ce Poll every 20 seconds
* 00e0e0f Read release settings from CI instead
* 0b57790 (replaced) Add release settings
| * 2e920e5 Add release settings
|/
* be53a5b Add vent control
* c7f3f89 Add sensor polling
* c95dd78 Start greenhouse controller
```

A commit marked `(replaced)` with an orphaned twin sharing its message is the
signature of `git replace`: the repo has a mapping that tells git to show a
different object in place of the original whenever that original commit ID
is referenced.

## 3. Finding the replace mapping

```
git replace -l
cat .git/packed-refs
```

`packed-refs` contained the mapping explicitly:

```
2e920e5... refs/replace/0b57790...
```

i.e. "whenever something asks for commit `0b57790`, show `2e920e5` instead."

## 4. Comparing the real commit to its replacement

Git tooling respects replace objects by default, so the trick is to bypass
that with `--no-replace-objects`:

```
git --no-replace-objects show 0b57790      # the TRUE original commit
git --no-replace-objects show 2e920e5      # the sanitized stand-in
```

The original commit's diff added a `release.env` file containing the real
secret token. The replacement commit has the same filename and same commit
message/metadata, but the file's content was swapped for an inert placeholder
value — designed to look like nothing sensitive was ever there, while
`git log` / `git show` (without the flag) only ever display the replacement.

## 5. Why this "history cleanup" doesn't work

`git replace` creates a **pointer redirection**, not a rewrite:

- The original commit and its blob are never deleted.
- They remain as ordinary loose objects under `.git/objects/<xx>/<rest>`.
- Any tool or person who bypasses the replacement mapping
  (`--no-replace-objects`, or simply reading the loose object with
  `git cat-file -p <original-hash>` directly) sees the untouched original.
- Packaging the repo's `.git` directory (as was done to build this
  challenge) ships those loose objects along with everything else.

So the team's claim — "history has been tidied up and is now safe to
share" — was false. The secret was never removed, only hidden from the
default view.

## Commands used (for reference)

```
git log --all --oneline --graph --decorate
git replace -l
cat .git/packed-refs
git --no-replace-objects show <original-commit-hash>
git --no-replace-objects show <replacement-commit-hash>
```

(These are the discrete investigative steps, not a single combined script —
each one answers a different question: what does history look like, is
there a replace mapping, what does the mapping point to, and what's actually
inside each side of it.)

## Flag

```
NxCTF{[REDACTED]}
```

## Root cause / lesson

`git replace` (and similarly, a `git filter-branch`/`filter-repo` rewrite
that leaves old objects unpruned) only changes what's *shown*, not what's
*stored*. Genuinely removing a secret from git history requires rewriting
history **and** expiring/pruning the old objects (e.g.
`git reflog expire --expire=now --all && git gc --prune=now`), and even then,
anyone who already cloned or was handed a copy of the old `.git` directory
still has the original data. The only fully reliable fix for a leaked secret
is to **rotate/invalidate it** — removing it from history is a good hygiene
practice, but it is not itself a security control.
