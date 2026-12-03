# Git Rebase & Stacked Branches: Practical Guide

A hands-on reference for rebasing feature branches onto `main`, updating stacked branches bottom-up with `git rebase --onto`, recovering lost base hashes, and running a local sandbox script.

---

## 1. Basic Rebase onto `main`

Use `git rebase` to replay your feature branch's commits on top of the latest `main` branch for a clean, linear history.

### Scenario

You branched `feature` from `C2`, added commits `F1` and `F2`, and someone merged `C3` into `main`.

```text
C1 --- C2 --- C3          (main)
        \
         F1 --- F2        (feature)
```

### Commands

```bash
git switch feature
git rebase main
```

### Result

Git replays `F1` and `F2` onto `C3` as new commits (`F1'` and `F2'`):

```text
C1 --- C2 --- C3                (main)
               \
                F1' --- F2'     (feature)
```

### Handling Conflicts Mid-Rebase

```bash
# 1. Resolve conflict markers (<<<<<<<, =======, >>>>>>>) in the affected file(s)
# 2. Stage the resolved file(s)
git add <file>

# 3. Continue replaying remaining commits
git rebase --continue

# (Optional) Cancel and restore pre-rebase state
git rebase --abort
```

### Pushing Rebased History

```bash
git push --force-with-lease origin feature
```

---

## 2. How `git rebase --onto` Works

When a lower branch in a stack is rebased or amended, its commit hashes change. You use `git rebase --onto` to move only the dependent branch's unique commits onto the updated base.

### Syntax & Roles

```bash
git rebase --onto <new_base> <old_base> <branch>
```

| Argument | Role | Example |
| :--- | :--- | :--- |
| **`<new_base>`** | Destination where replayed commits will land | `feature-1` |
| **`<old_base>`** | **Exclusive lower bound** (stop/cut line; excluded from replay) | `"$OLD_F1"` |
| **`<branch>`** | Target branch whose commits *after* `<old_base>` get replayed | `feature-2` |

### Visual Walkthrough

Before `--onto`, `feature-1` has moved to `F1b'`, while `feature-2` still branches off the old `F1b` (`$OLD_F1`):

```text
C0 --- C1 --- F1a' --- F1b'                  (feature-1 = NEW BASE)
        \
         [F1a --- F1b]  ($OLD_F1 = exclusive lower bound; excluded)
                   \
                    F2a --- F2b              (only these get replayed onto F1b')
```

Git evaluates the two-dot range `"$OLD_F1"..feature-2`:
* `F1a` and `F1b` (`$OLD_F1`) are **excluded**.
* `F2a` and `F2b` are **replayed** onto `F1b'`:

```text
C0 --- C1 --- F1a' --- F1b'                    (feature-1)
                        \
                         F2a' --- F2b'         (feature-2)
```

---

## 3. Why Not Just Run `git rebase feature-1 feature-2`? (`git merge-base`)

When you run `git rebase feature-1 feature-2` without `--onto`, Git calculates the **merge base** (common ancestor) between `feature-1` and `feature-2` to decide which commits to replay.

### How `git merge-base` Changes After Rebasing `feature-1`

**Before** `feature-1` is rebased onto `C1`, `feature-1` is an ancestor of `feature-2`:

```bash
git merge-base feature-1 feature-2
# Output: <hash-of-F1b>
```

**After** `feature-1` is rebased onto `C1` (creating `F1a'` and `F1b'`), `feature-1` and `feature-2` diverge at `C0`:

```text
C0 --- C1 --- F1a' --- F1b'                  (feature-1)
        \
         F1a --- F1b --- F2a --- F2b         (feature-2)
```

```bash
git merge-base feature-1 feature-2
# Output: <hash-of-C0>  (NOT F1b!)
```

Because `git merge-base` now returns `C0`, a plain `git rebase feature-1 feature-2` treats **all four commits** (`F1a`, `F1b`, `F2a`, `F2b`) as candidates to replay onto `F1b'`. If `F1a` or `F1b` was amended or changed during the rebase, Git can hit unnecessary conflicts or try to reapply stale commits.

Passing `"$OLD_F1"` to `--onto` explicitly overrides `C0` and tells Git to start replaying strictly after `F1b`.

---

## 4. Rebasing a 2-Branch Stack When `main` Moves Forward

Update stacked branches **bottom-up**, starting with the branch closest to `main`.

### Scenario

```text
C1 --- C2 --- C3               (main)
        \
         F1a --- F1b           (feature-1)
                  \
                   F2a --- F2b (feature-2)
```

### Step 1: Save `feature-1`'s Old Tip and Rebase onto `main`

```bash
git switch feature-1
OLD_F1=$(git rev-parse HEAD)
git rebase main
```

### Step 2: Replay `feature-2` onto the Updated `feature-1`

```bash
git rebase --onto feature-1 "$OLD_F1" feature-2
```

### Result & Push

```text
C1 --- C2 --- C3                        (main)
               \
                F1a' --- F1b'           (feature-1)
                         \
                          F2a' --- F2b' (feature-2)
```

```bash
git push --force-with-lease origin feature-1 feature-2
```

---

## 5. Rebasing a 3-Branch Stack (`feature-1` $\rightarrow$ `feature-2` $\rightarrow$ `feature-3`)

For deeper stacks, record each branch's old tip before rewriting it so the next branch above has its exact `<old_base>`.

### Starting State

```text
C0 --- C1                                    (main)
        \
         F1a --- F1b                         (feature-1; OLD_F1 = F1b)
                  \
                   F2a --- F2b               (feature-2; OLD_F2 = F2b)
                            \
                             F3a --- F3b     (feature-3)
```

### Step-by-Step Commands

```bash
# 1. Save OLD_F1 and rebase feature-1 onto main
OLD_F1=$(git rev-parse feature-1)
git switch feature-1
git rebase main

# 2. Save OLD_F2 BEFORE moving feature-2, then rebase feature-2 onto feature-1
OLD_F2=$(git rev-parse feature-2)
git rebase --onto feature-1 "$OLD_F1" feature-2

# 3. Rebase feature-3 onto the updated feature-2
git rebase --onto feature-2 "$OLD_F2" feature-3

# 4. Push all three branches
git push --force-with-lease origin feature-1 feature-2 feature-3
```

### Final Result

```text
C0 --- C1 --- F1a' --- F1b' --- F2a' --- F2b' --- F3a' --- F3b'  (feature-3)
                       ^                 ^                   ^
                  (feature-1)       (feature-2)         (feature-3)
```

---

## 6. Amending or Editing a Commit in `feature-1` and Updating `feature-2`

When review feedback requires changing a commit in `feature-1`, capture `$OLD_F1` first so you can re-anchor `feature-2` afterward.

### Case A: Amending the Latest Commit (`F1b`)

```bash
git switch feature-1
OLD_F1=$(git rev-parse HEAD)

# Make your file edits, then stage and amend
git add <files>
git commit --amend

# Rebase feature-2 onto the updated feature-1
git rebase --onto feature-1 "$OLD_F1" feature-2
```

### Case B: Editing an Older Commit (`F1a`)

```bash
git switch feature-1
OLD_F1=$(git rev-parse HEAD)

# Start interactive rebase back to main
git rebase -i main
# Mark F1a as "edit" (or "e"), save, and close editor

# Make your edits, stage, amend, and finish the rebase
git add <files>
git commit --amend
git rebase --continue

# Rebase feature-2 onto the updated feature-1
git rebase --onto feature-1 "$OLD_F1" feature-2
```

---

## 7. Recovering a Lost `$OLD_F1` or Undoing a Wrong Rebase

If you forget to save `$OLD_F1` before rebasing `feature-1` (or open a new terminal session), recover it from the reflog or commit graph:

### Option A: Find the Old Commit in `git reflog`

```bash
git reflog -n 15
# Look for the entry just before "rebase (start)" or "commit (amend)"
# Copy its commit hash (e.g., a1b2c3d) and run:
git rebase --onto feature-1 a1b2c3d feature-2
```

### Option B: Inspect the Graph Directly

```bash
git log --oneline --graph --decorate main feature-1 feature-2
# Find the parent commit right below feature-2's commits and pass it as <old_base>
```

### Fixing an Accidental Rebase (`git rebase feature-3` While on `feature-2`)

If you mistakenly rebase a lower branch onto a higher branch (reversing their order):

```bash
# If rebase is still in progress:
git rebase --abort

# If rebase already completed:
git reflog -n 5
git switch feature-2
git reset --hard <hash-of-feature-2-before-rebase>
```

---

## 8. Hands-On Local Sandbox Script

Copy and paste this script into a terminal (bash/zsh or Git Bash) to test `git merge-base`, `$OLD_F1`, and stacked rebases in an isolated `/tmp` repository:

```bash
# 1. Initialize sandbox repo
mkdir -p /tmp/git-rebase-lab && cd /tmp/git-rebase-lab
git init -b main
git config user.name "Dev User"
git config user.email "dev@example.com"

# 2. Base commits on main
echo "v1" > app.txt
git add app.txt && git commit -m "C1: initial app"
echo "v2" >> app.txt
git add app.txt && git commit -m "C2: add v2"

# 3. Create feature-1 off main
git switch -c feature-1
echo "f1-part1" > feature1.txt
git add feature1.txt && git commit -m "F1a: start feature 1"
echo "f1-part2" >> feature1.txt
git add feature1.txt && git commit -m "F1b: finish feature 1"

# 4. Create feature-2 stacked on feature-1
git switch -c feature-2
echo "f2-part1" > feature2.txt
git add feature2.txt && git commit -m "F2a: start feature 2"
echo "f2-part2" >> feature2.txt
git add feature2.txt && git commit -m "F2b: finish feature 2"

# 5. Advance main
git switch main
echo "v3-hotfix" >> app.txt
git add app.txt && git commit -m "C3: main moves forward"

echo "--- Merge-base BEFORE rebasing feature-1 (points to F1b) ---"
git merge-base feature-1 feature-2

# 6. Save OLD_F1 and rebase feature-1 onto main
git switch feature-1
OLD_F1=$(git rev-parse HEAD)
git rebase main

echo "--- Merge-base AFTER rebasing feature-1 (falls back to C2!) ---"
git merge-base feature-1 feature-2
echo "Saved OLD_F1 (F1b): $OLD_F1"

# 7. Re-anchor feature-2 onto updated feature-1 using --onto
git rebase --onto feature-1 "$OLD_F1" feature-2

echo "--- Final stacked graph ---"
git log --oneline --graph --all

# Clean up when finished:
# cd ~ && rm -rf /tmp/git-rebase-lab
```