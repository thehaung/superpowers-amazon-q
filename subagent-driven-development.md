---
name: subagent-driven-development
description: Use when executing implementation plans with independent tasks in the current session
---

# Iterative Development (Amazon Q Adaptation of Subagent-Driven Development)

Execute a plan by explicitly breaking it into tasks, with a two-stage review after each: spec compliance review first, then code quality review.

**Why this approach:** In environments without autonomous subagents (like Amazon Q), you must enforce strict context boundaries manually. By instructing the AI to review its own work against the spec *before* moving on, you prevent context drift and ensure high quality.

**Core principle:** One task at a time + two-stage review (spec then quality) = high quality, fast iteration

## When to Use

**Use when:**
- Executing a multi-step implementation plan.
- Staying in the current session.
- Tasks are well-defined.

## The Process

### Per Task Execution

1. **Provide Task & Context:** Give Amazon Q the exact text of the task and relevant context.
2. **Implementation:** Amazon Q implements the code and tests.
3. **Stage 1: Spec Review:** Explicitly ask Amazon Q: "Does this code meet all requirements of the spec? Do not review code quality yet, just functionality."
4. **Fix Spec Gaps:** If gaps exist, instruct Amazon Q to fix them.
5. **Stage 2: Quality Review:** Once spec-compliant, ask: "Now perform a code quality review. Are there any architectural, performance, or styling issues?"
6. **Fix Quality Issues:** Address any raised issues.
7. **Mark Complete:** Mark the task complete in your tracker.

## Handling Implementation Status

If Amazon Q gets stuck during implementation:

**NEEDS_CONTEXT:** If it hallucinates or asks for context, use `@workspace` to point it to the right files or provide the missing context.
**BLOCKED:** If it cannot complete the task:
1. If the task requires more reasoning, ask it to break the problem down.
2. If the task is too large, break it into smaller pieces manually.

## Example Workflow

```
You: "I want to work on Task 1: Hook installation script. Context: user level (~/.config/hooks/)."

Amazon Q: [Implements install-hook command and tests]

You: "Please perform a spec compliance review. Did you meet all requirements from Task 1?"

Amazon Q: "Spec review: Yes, but I missed the --force flag mentioned in the original spec."

You: "Please add the --force flag."

Amazon Q: [Adds flag]

You: "Now perform a code quality review on the hook script."

Amazon Q: "Code quality is good, but there's a magic number for the file permissions (0755)."

You: "Extract that into a constant."

Amazon Q: [Extracts constant]

You: "Great, moving to Task 2."
```

## Advantages

**Quality gates:**
- Two-stage review: spec compliance, then code quality
- Review loops ensure fixes actually work
- Spec compliance prevents over/under-building
- Code quality ensures implementation is well-built

## Red Flags

**Never:**
- Start implementation on main/master branch without explicit user consent
- Skip reviews (spec compliance OR code quality)
- Proceed with unfixed issues
- Accept "close enough" on spec compliance
- **Start code quality review before spec compliance is ✅** (wrong order)
- Move to next task while either review has open issues

## Supporting Prompt Templates

You can refer to the detailed prompt templates located at:
- **Implementer Prompt:** `$HOME/.aws/.amazonq/prompts/scripts/subagent-driven-development/implementer-prompt.md`
- **Spec Reviewer Prompt:** `$HOME/.aws/.amazonq/prompts/scripts/subagent-driven-development/spec-reviewer-prompt.md`
- **Code Quality Reviewer Prompt:** `$HOME/.aws/.amazonq/prompts/scripts/subagent-driven-development/code-quality-reviewer-prompt.md`