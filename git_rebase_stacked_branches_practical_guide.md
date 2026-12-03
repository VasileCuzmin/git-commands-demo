# Git Rebase & Stacked Branches: Practical Guide

A hands-on reference for rebasing a feature branch onto `main`, updating stacked branches bottom-up, and amending commits in the middle of a stack.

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
# 1. Resolve conflict markers in the affected file(s)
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

## 2. Rebasing a Stack When `main` Moves Forward

When `feature-2` is stacked on top of `feature-1` and `main` advances, update the stack **bottom-up** using `git rebase --onto`.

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

`git rebase --onto <new-base> <old-base> <branch>` moves only the commits after `$OLD_F1` onto the new `feature-1`:

```bash
git rebase --onto feature-1 "$OLD_F1" feature-2
```

### Result

```text
C1 --- C2 --- C3                        (main)
               \
                F1a' --- F1b'           (feature-1)
                         \
                          F2a' --- F2b' (feature-2)
```

### Step 3: Push Both Branches

```bash
git push --force-with-lease origin feature-1 feature-2
```

---

## 3. Amending or Editing a Commit in `feature-1` and Updating `feature-2`

When review feedback requires changing a commit in `feature-1`, save `feature-1`'s tip first so you can cleanly restack `feature-2` afterward.

### Scenario

```text
C1 --- C2                       (main)
        \
         F1a --- F1b            (feature-1)
                  \
                   F2a --- F2b  (feature-2)
```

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

### Result

```text
C1 --- C2                                (main)
        \
         F1a' --- F1b'                   (feature-1)
                   \
                    F2a' --- F2b'        (feature-2)
```

### Push Both Updated Branches

```bash
git push --force-with-lease origin feature-1 feature-2
```

---

## Quick Tips for Stacked PRs

- **Minimize file overlap:** Keep shared files across stacked PRs to a minimum so bottom-up rebases rarely conflict.
- **Keep stacks shallow:** Shorter chains (2–3 PRs) are faster to rebase and easier to review.
- **Always use `--force-with-lease`:** It prevents overwriting remote commits if someone else pushed to the branch.