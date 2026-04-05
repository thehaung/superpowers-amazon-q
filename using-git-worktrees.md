---
name: using-git-worktrees
description: Use when starting feature work that needs isolation from current workspace or before executing implementation plans - creates isolated git worktrees with smart directory selection and safety verification
---

# Using Git Worktrees

## Overview

Git worktrees create isolated workspaces sharing the same repository, allowing work on multiple branches simultaneously without switching.

**Core principle:** Systematic directory selection + safety verification = reliable isolation.

**Announce at start:** "I'm using the using-git-worktrees prompt to set up an isolated workspace."

## Directory Selection Process

Since Amazon Q cannot execute terminal commands directly, guide the user through this process:

### 1. Check Existing Directories

Instruct the user to check for existing worktree directories:
```bash
ls -d .worktrees 2>/dev/null     # Preferred (hidden)
ls -d worktrees 2>/dev/null      # Alternative
```

**If found:** Instruct them to use that directory. If both exist, `.worktrees` wins.

### 2. Safety Verification

**MUST verify directory is ignored before creating worktree:**

Instruct the user to verify:
```bash
git check-ignore -q .worktrees 2>/dev/null || git check-ignore -q worktrees 2>/dev/null
```

**If NOT ignored:**
1. Add appropriate line to .gitignore
2. Commit the change
3. Proceed with worktree creation

### 3. Creation Steps

Provide the user with these exact commands to run:

```bash
# 1. Create Worktree
git worktree add ".worktrees/<feature-name>" -b "feature/<feature-name>"
cd ".worktrees/<feature-name>"

# 2. Run Project Setup (Adjust based on project type)
npm install # or cargo build, pip install, etc.
```

### 4. Verify Clean Baseline

Instruct the user to run tests to ensure the worktree starts clean:

```bash
# Examples - use project-appropriate command
npm test
cargo test
pytest
go test ./...
```

**If tests fail:** Ask the user to report failures and investigate.
**If tests pass:** Ready to implement.

## Common Mistakes

### Skipping ignore verification
- **Problem:** Worktree contents get tracked, pollute git status
- **Fix:** Always instruct the user to use `git check-ignore` before creating project-local worktree

### Proceeding with failing tests
- **Problem:** Can't distinguish new bugs from pre-existing issues
- **Fix:** Report failures, get explicit permission to proceed