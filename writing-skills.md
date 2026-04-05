---
name: writing-skills
description: Use when creating new prompts or verifying prompts work before deployment
---

# Writing Prompts for Amazon Q

## Overview

**Writing prompts IS Test-Driven Development applied to process documentation.**

You write test cases (pressure scenarios), watch them fail (baseline behavior), write the prompt (documentation), watch tests pass (AI complies), and refactor (close loopholes).

**Core principle:** If you didn't watch the AI fail without the prompt, you don't know if the prompt teaches the right thing.

## What is a Prompt?

A **prompt** (or skill) is a reference guide for proven techniques, patterns, or tools. It helps Amazon Q find and apply effective approaches based on your instructions.

**Prompts are:** Reusable techniques, patterns, tools, reference guides
**Prompts are NOT:** Narratives about how you solved a problem once

## TDD Mapping for Prompts

| TDD Concept | Prompt Creation |
|-------------|----------------|
| **Test case** | Pressure scenario in Amazon Q chat |
| **Production code** | Prompt document (`.md`) |
| **Test fails (RED)** | Amazon Q violates rule without prompt |
| **Test passes (GREEN)** | Amazon Q complies with prompt loaded via `@workspace` |
| **Refactor** | Close loopholes while maintaining compliance |

## Structure

For Amazon Q, output flat Markdown files (`<prompt-name>.md`). Keep them concise and focused. 

**Frontmatter (YAML):**
- Include `name` and `description`
- `description`: Third-person, describes ONLY when to use (NOT what it does)
- Start with "Use when..."

## Claude Search Optimization (CSO)

Even though Amazon Q loads prompts differently, concise and keyword-rich files help its semantic understanding.

**Target word counts:**
- Workflows: <150 words each
- Other prompts: <500 words (still be concise)

## Cross-Referencing Other Prompts

Use the prompt name only, telling the user to load it:
- ✅ Good: `**REQUIRED PROMPT:** Please load test-driven-development`
- ❌ Bad: `@skills/testing/test-driven-development/SKILL.md` (invalid path in Amazon Q flat structure)

## Code Examples

**One excellent example beats many mediocre ones**

Choose most relevant language:
- Testing techniques → TypeScript/JavaScript
- System debugging → Shell/Python

## The Iron Law

```
NO PROMPT WITHOUT A FAILING TEST FIRST
```

Write the prompt before testing? Delete it. Start over.

## Common Rationalizations for Skipping Testing

| Excuse | Reality |
|--------|---------|
| "Prompt is obviously clear" | Clear to you ≠ clear to the AI. Test it. |
| "It's just a reference" | References can have gaps, unclear sections. Test retrieval. |
| "Testing is overkill" | Untested prompts have issues. Always. |

## Bulletproofing Prompts Against Rationalization

Don't just state the rule - forbid specific workarounds:

<Bad>
```markdown
Write code before test? Delete it.
```
</Bad>

<Good>
```markdown
Write code before test? Delete it. Start over.

**No exceptions:**
- Don't keep it as "reference"
- Don't "adapt" it while writing tests
```
</Good>

## Supporting References

For more detailed information, review the scripts and guidelines located in:
- **Anthropic Best Practices:** `$HOME/.aws/.amazonq/prompts/scripts/writing-skills/anthropic-best-practices.md`
- **Testing Skills:** `$HOME/.aws/.amazonq/prompts/scripts/writing-skills/testing-skills-with-subagents.md`
- **Persuasion Principles:** `$HOME/.aws/.amazonq/prompts/scripts/writing-skills/persuasion-principles.md`
- **Graphviz Conventions:** `$HOME/.aws/.amazonq/prompts/scripts/writing-skills/graphviz-conventions.dot`