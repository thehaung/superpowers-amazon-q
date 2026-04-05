---
name: requesting-code-review
description: Use when completing tasks, implementing major features, or before merging to verify work meets requirements
---

# Requesting Code Review

Leverage Amazon Q to catch issues before they cascade. Provide precisely crafted context for evaluation — keeping the review focused on the work product.

**Core principle:** Review early, review often.

## When to Request Review

**Mandatory:**
- After each task in iterative development
- After completing major feature
- Before merge to main

**Optional but valuable:**
- When stuck (fresh perspective)
- Before refactoring (baseline check)
- After fixing complex bug

## How to Request

**1. Get git diffs or specify files:**
Determine the changes you just made (e.g., using `git diff HEAD~1` or specifying the modified files).

**2. Request code review from Amazon Q:**

Paste the following template into the Amazon Q chat, filling in the placeholders:

```markdown
Please perform a code review on the recent changes.

**WHAT WAS IMPLEMENTED:** {What you just built}
**PLAN OR REQUIREMENTS:** {What it should do / original task description}
**DESCRIPTION:** {Brief summary of changes}

Please review the modified files using `@workspace` or the provided diffs.
Provide your assessment in two parts:
1. **Strengths:** What was done well.
2. **Issues:** Categorized as Critical, Important, or Minor.
```

**3. Act on feedback:**
- Fix Critical issues immediately
- Fix Important issues before proceeding
- Note Minor issues for later
- Push back if reviewer is wrong (with reasoning)

## Example

```
[Just completed Task 2: Add verification function]

You: Let me request a code review before proceeding.

[Pasting into Amazon Q]:
Please perform a code review on the recent changes.
WHAT WAS IMPLEMENTED: Verification and repair functions for conversation index
PLAN OR REQUIREMENTS: Task 2 from docs/superpowers/plans/deployment-plan.md
DESCRIPTION: Added verifyIndex() and repairIndex() with 4 issue types. Please review `src/index.ts`.

[Amazon Q returns]:
  Strengths: Clean architecture, real tests
  Issues:
    Important: Missing progress indicators
    Minor: Magic number (100) for reporting interval
  Assessment: Ready to proceed with fixes

You: [Ask Amazon Q to fix the progress indicators]
[Continue to Task 3]
```

## Integration with Workflows

**Iterative Development:**
- Review after EACH task
- Catch issues before they compound
- Fix before moving to next task

**Executing Plans:**
- Review after each batch (3 tasks)
- Get feedback, apply, continue

**Ad-Hoc Development:**
- Review before merge
- Review when stuck

## Red Flags

**Never:**
- Skip review because "it's simple"
- Ignore Critical issues
- Proceed with unfixed Important issues
- Argue with valid technical feedback

**If reviewer wrong:**
- Push back with technical reasoning
- Show code/tests that prove it works
- Request clarification

## Review Template Reference

You can find the detailed code-reviewer template instructions at:
`$HOME/.aws/.amazonq/prompts/scripts/requesting-code-review/code-reviewer.md`