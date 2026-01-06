---
name: git-advanced
description: |
  Advanced git operations including complex rebase strategies, commit surgery, and history manipulation.
  Based on geoffjay's claude-plugins.

  TRIGGERS: Complex rebases, commit surgery, history rewriting, squashing, fixups, submodule operations.

  USE when: User needs to perform complex git operations like rewriting history or advanced merging.
---

# Git Advanced Operations

**Source**: [geoffjay/claude-plugins](https://github.com/geoffjay/claude-plugins)
**Philosophy**: Precise control over git history when needed, with safety rails.

---

## Safety First

**Before ANY history rewriting:**

1. **Ensure branch is not pushed** (or you have force-push permission)
2. **Create backup branch**: `git branch backup-$(date +%Y%m%d)`
3. **Confirm with user** before destructive operations
4. **Never rewrite shared history** without explicit approval

---

## Interactive Rebase Operations

### Starting Interactive Rebase

```bash
# Rebase last N commits
git rebase -i HEAD~N

# Rebase from specific commit (exclusive)
git rebase -i <commit-hash>^

# Rebase onto different branch
git rebase -i --onto target-branch source-branch
```

### Rebase Commands

| Command | Shorthand | Description |
|---------|-----------|-------------|
| `pick` | `p` | Use commit as-is |
| `reword` | `r` | Use commit, but edit message |
| `edit` | `e` | Use commit, but stop for amending |
| `squash` | `s` | Meld into previous commit, keep both messages |
| `fixup` | `f` | Meld into previous commit, discard this message |
| `exec` | `x` | Run command (shell) after commit |
| `drop` | `d` | Remove commit entirely |

### Common Patterns

**Squash last 3 commits:**
```bash
git rebase -i HEAD~3
# Change 'pick' to 'squash' on commits 2 and 3
```

**Reorder commits:**
```bash
git rebase -i HEAD~4
# Simply reorder the lines in the editor
```

**Edit commit message:**
```bash
git rebase -i HEAD~2
# Change 'pick' to 'reword' on target commit
```

---

## Commit Surgery

### Amending Commits

**Amend most recent commit:**
```bash
# Add staged changes to last commit
git commit --amend

# Just change the message
git commit --amend -m "New message"

# Add changes without editing message
git commit --amend --no-edit
```

**Amend older commit:**
```bash
# Start interactive rebase
git rebase -i <commit>^

# Mark commit as 'edit'
# Make your changes
git add .
git commit --amend
git rebase --continue
```

### Splitting Commits

```bash
# During interactive rebase, mark commit as 'edit'
git rebase -i HEAD~3

# When stopped at commit:
git reset HEAD^              # Unstage the commit
git add -p                   # Add changes selectively
git commit -m "First part"
git add .
git commit -m "Second part"
git rebase --continue
```

---

## Fixup Commits

### Creating Fixup Commits

```bash
# Stage your fix
git add .

# Create fixup commit (will auto-squash into target)
git commit --fixup=<target-commit-hash>

# Or with message
git commit --fixup=amend:<target-commit-hash>
```

### Auto-Squashing

```bash
# Automatically squash all fixup commits
git rebase -i --autosquash HEAD~10

# Enable autosquash by default
git config --global rebase.autosquash true
```

---

## Branch Operations

### Cherry-Picking

```bash
# Single commit
git cherry-pick <commit-hash>

# Range of commits
git cherry-pick <start-hash>^..<end-hash>

# Without committing (stage only)
git cherry-pick -n <commit-hash>

# Resolve conflicts and continue
git cherry-pick --continue

# Abort cherry-pick
git cherry-pick --abort
```

### Merging Strategies

```bash
# Standard merge
git merge feature-branch

# Squash merge (single commit)
git merge --squash feature-branch
git commit -m "feat: merged feature-branch"

# No fast-forward (always create merge commit)
git merge --no-ff feature-branch

# Fast-forward only (fail if not possible)
git merge --ff-only feature-branch
```

---

## Recovery Operations

### Reflog Recovery

```bash
# View reflog (all recent HEAD changes)
git reflog

# Recover deleted branch
git checkout -b recovered-branch <reflog-hash>

# Recover after bad rebase
git reset --hard <reflog-hash-before-rebase>
```

### Undoing Operations

```bash
# Undo last commit (keep changes staged)
git reset --soft HEAD^

# Undo last commit (keep changes unstaged)
git reset HEAD^

# Undo last commit (discard changes - DANGEROUS)
git reset --hard HEAD^

# Undo a pushed commit (create reverting commit)
git revert <commit-hash>

# Undo merge (if not pushed)
git reset --hard ORIG_HEAD
```

---

## Recommended Git Workflow

### Branch Naming
```
feature/{{PROJECT_PREFIX}}-123-brief-description
bugfix/{{PROJECT_PREFIX}}-456-fix-thing
hotfix/{{PROJECT_PREFIX}}-789-critical-fix
```

### Commit Message Format
```
type(scope): description

[optional body]

[optional footer]
```

**Types**: feat, fix, refactor, docs, test, chore, perf

### Before Merging to Main
```bash
# Ensure clean history
git rebase -i main
# Squash WIP commits
# Ensure meaningful commit messages
# Run tests
npm test
# Push (may need force for rebased branch)
git push --force-with-lease
```

---

## Safety Checklist

Before ANY history rewriting:

- [ ] Is this a local-only branch? (If no, get approval for force push)
- [ ] Created backup branch?
- [ ] Understand exactly what will change?
- [ ] Have a way to recover if it goes wrong?

**When in doubt, DON'T rewrite shared history.**
