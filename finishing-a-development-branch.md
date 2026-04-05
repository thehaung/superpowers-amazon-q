---
name: finishing-a-development-branch
description: Use when implementation is complete, all tests pass, and you need to decide how to integrate the work - guides completion of development work by presenting structured options for merge, PR, or cleanup
---

# Finishing a Development Branch

## Overview

Guide completion of development work by presenting clear options and handling chosen workflow.

**Core principle:** Verify tests → Present options → Execute choice → Clean up.

**Announce at start:** "I'm using the finishing-a-development-branch prompt to complete this work."

## The Process

### Step 1: Verify Tests

**Before presenting options, instruct the user to verify tests pass:**

```markdown
"Please run your project's test suite to verify everything passes before we complete this branch:"
```

**If the user reports tests fail:**
Stop. Ask the user to paste the failures and help fix them. Don't proceed to Step 2.

**If the user reports tests pass:** Continue to Step 2.

### Step 2: Determine Base Branch

Ask the user: "This branch split from main - is that correct? If not, what is the base branch?"

### Step 3: Present Options

Present exactly these 4 options:

```
Implementation complete. What would you like to do?

1. Merge back to base branch locally
2. Push and create a Pull Request
3. Keep the branch as-is (I'll handle it later)
4. Discard this work

Which option?
```

**Don't add explanation** - keep options concise.

### Step 4: Execute Choice

Since you cannot run terminal commands directly, guide the user to execute the appropriate commands or use their IDE integration.

#### Option 1: Merge Locally

Provide these instructions to the user:
```bash
# Switch to base branch
git checkout <base-branch>

# Pull latest
git pull

# Merge feature branch
git merge <feature-branch>

# Verify tests on merged result
# (Run your test command)

# If tests pass
git branch -d <feature-branch>
```

#### Option 2: Push and Create PR

Provide these instructions to the user:
```bash
# Push branch
git push -u origin <feature-branch>

# Create PR via UI or CLI
gh pr create --title "<title>" --body "..."
```
Provide the user with a draft PR title and body summary based on the work done.

#### Option 3: Keep As-Is

Acknowledge the choice: "Keeping branch as-is. You can return to it later."

#### Option 4: Discard

**Confirm first:**
```
This will permanently delete the branch and all its commits.
Are you sure you want to discard this work? Please reply 'discard' to confirm.
```

If confirmed, instruct the user:
```bash
git checkout <base-branch>
git branch -D <feature-branch>
```

## Quick Reference

| Option | Merge | Push | Keep Worktree | Cleanup Branch |
|--------|-------|------|---------------|----------------|
| 1. Merge locally | ✓ | - | - | ✓ |
| 2. Create PR | - | ✓ | ✓ | - |
| 3. Keep as-is | - | - | ✓ | - |
| 4. Discard | - | - | - | ✓ (force) |

## Common Mistakes

**Skipping test verification**
- **Problem:** Merge broken code, create failing PR
- **Fix:** Always verify tests before offering options

**Open-ended questions**
- **Problem:** "What should I do next?" → ambiguous
- **Fix:** Present exactly 4 structured options