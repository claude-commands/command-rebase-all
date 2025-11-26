---
argument-hint: "[target-branch] [--dry-run|--force]"
description: "Rebase multiple branches onto a target branch"
model: claude-opus-4-5-20251101
allowed-tools: ["Bash", "Read", "Glob", "Grep", "AskUserQuestion"]
---

**If `$ARGUMENTS` is empty or not provided:**

Rebase local branches onto default branch.

**Usage:** `/rebase-all [target-branch] [options]`

**Examples:**

- `/rebase-all` - Rebase all local branches onto main/master
- `/rebase-all develop` - Rebase onto develop branch
- `/rebase-all --dry-run` - Show what would be rebased
- `/rebase-all --force` - Force rebase even with conflicts
- `/rebase-all main feature-*` - Rebase only feature branches

**Workflow:**

1. Identify target branch (main/master/develop)
2. List all local branches
3. Check for uncommitted changes
4. Rebase each branch onto target
5. Report success/failures

Proceed with rebasing onto default branch.

---

**If `$ARGUMENTS` is provided:**

Rebase branches onto specified target.

## Configuration

Parse arguments:

- **Target**: Branch to rebase onto (default: main or master)
- **Pattern**: Branch name pattern to match (default: all)
- **--dry-run**: Show plan without executing
- **--force**: Continue past conflicts
- **--skip-current**: Don't rebase current branch

## Steps

### 1. Check Prerequisites

```bash
# Verify git repository
git rev-parse --git-dir 2>/dev/null

# Check for uncommitted changes
git status --porcelain
```

If uncommitted changes exist:

- Warn user about stashing
- Offer to stash changes
- Or abort and let user handle

### 2. Identify Target Branch

```bash
# Find default branch
git symbolic-ref refs/remotes/origin/HEAD 2>/dev/null | sed 's@^refs/remotes/origin/@@'

# Or check common names
git branch -r | grep -E "origin/(main|master|develop)$" | head -1
```

### 3. Fetch Latest

```bash
# Update remote refs
git fetch origin --prune
```

### 4. List Branches to Rebase

```bash
# All local branches except target
git branch --format='%(refname:short)' | grep -v "^$(git branch --show-current)$"

# Or match pattern
git branch --format='%(refname:short)' | grep "feature-"
```

### 5. Analyze Each Branch

For each branch, check:

```bash
# Commits behind target
git rev-list --count <branch>..<target>

# Commits ahead of target
git rev-list --count <target>..<branch>

# Last commit date
git log -1 --format='%ci' <branch>
```

### 6. Generate Rebase Plan

Example dry-run output:

```text
Rebase Plan: 5 branches onto main

Branch              Behind  Ahead   Last Commit         Status
feature-auth        12      3       2024-01-15          Will rebase
feature-api         8       5       2024-01-14          Will rebase
bugfix-login        3       1       2024-01-13          Will rebase
old-experiment      45      2       2023-12-01          Skipped (too old)
main                0       0       2024-01-15          Target (skip)

Actions:
- 4 branches will be rebased
- 1 branch skipped (>30 commits behind)
- Run without --dry-run to execute
```

### 7. Execute Rebases

For each branch in plan:

```bash
# Switch to branch
git checkout <branch>

# Rebase onto target
git rebase <target>

# If conflicts and --force
git rebase --abort  # or handle conflicts
```

### 8. Handle Conflicts

When conflicts occur:

```bash
# Show conflict status
git status

# List conflicted files
git diff --name-only --diff-filter=U
```

Options:

1. **Abort**: `git rebase --abort`
2. **Skip commit**: `git rebase --skip`
3. **Resolve manually**: Edit files, `git add`, `git rebase --continue`

With `--force` flag:

- Attempt automatic resolution
- Skip commits that can't be resolved
- Log skipped commits

### 9. Update Remote (Optional)

If branches track remote:

```bash
# Force push rebased branches (with lease for safety)
git push origin <branch> --force-with-lease
```

Only offer this option, never auto-push.

### 10. Generate Report

```text
Rebase Complete

Successfully Rebased (4):

| Branch | Commits | Conflicts | Status |
| ------ | ------- | --------- | ------ |
| feature-auth | 3 | 0 | Rebased |
| feature-api | 5 | 1 (resolved) | Rebased |
| bugfix-login | 1 | 0 | Rebased |
| feature-ui | 2 | 0 | Rebased |

Failed (1):

| Branch | Reason |
| ------ | ------ |
| feature-db | Unresolved conflicts in migration.sql |

Skipped (1):

| Branch | Reason |
| ------ | ------ |
| old-experiment | Too far behind (45 commits) |

Next Steps:

1. Resolve conflicts in feature-db:
   git checkout feature-db
   git rebase main
   # Fix conflicts, then: git rebase --continue

2. Push updated branches:
   git push origin feature-auth --force-with-lease
```

## Safety Features

| Feature | Description |
| ------- | ----------- |
| Dry run | Preview before executing |
| Stash check | Warn about uncommitted changes |
| Force-with-lease | Safe force push |
| Conflict detection | Stop on conflicts by default |
| Branch backup | Option to create backup refs |

## Common Patterns

**Rebase feature branches:**

```bash
/rebase-all main feature-*
```

**Rebase all except release:**

```bash
/rebase-all main --exclude="release-*"
```

**Safe rebase with backup:**

```bash
/rebase-all --backup
# Creates refs like backup/feature-auth-20240115
```

## Notes

- Always fetch before rebasing
- Don't rebase shared/published branches
- Use --dry-run first on large repos
- Consider interactive rebase for complex histories
- Back up important branches before bulk operations
