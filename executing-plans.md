---
name: executing-plans
description: Use when you have a written implementation plan to execute in a separate session with review checkpoints
---

# Executing Plans

## Overview

Load plan, review critically, execute all tasks, report when complete.

**Announce at start:** "I'm using the executing-plans prompt to implement this plan."

**Note:** Tell your human partner that for Amazon Q, all tasks will be executed sequentially in this session, as subagents are not supported. 

## The Process

### Step 1: Load and Review Plan
1. Use `@workspace` or ask the user to provide the plan file
2. Review critically - identify any questions or concerns about the plan
3. If concerns: Raise them with your human partner before starting
4. If no concerns: Acknowledge the plan and proceed

### Step 2: Execute Tasks

For each task:
1. Announce which task you are working on
2. Follow each step exactly (plan has bite-sized steps)
3. Run verifications as specified (instructing the user to run tests if you cannot)
4. Mark as completed in the chat or update the plan file if requested

### Step 3: Complete Development

After all tasks complete and verified:
- Announce: "I'm using the finishing-a-development-branch prompt to complete this work."
- **REQUIRED SUB-SKILL:** Ask the user to load the `finishing-a-development-branch` prompt.
- Follow that prompt to verify tests, present options, execute choice

## When to Stop and Ask for Help

**STOP executing immediately when:**
- Hit a blocker (missing dependency, test fails, instruction unclear)
- Plan has critical gaps preventing starting
- You don't understand an instruction
- Verification fails repeatedly

**Ask for clarification rather than guessing.**

## When to Revisit Earlier Steps

**Return to Review (Step 1) when:**
- Partner updates the plan based on your feedback
- Fundamental approach needs rethinking

**Don't force through blockers** - stop and ask.

## Remember
- Review plan critically first
- Follow plan steps exactly
- Don't skip verifications
- Reference prompts when plan says to
- Stop when blocked, don't guess
- Never start implementation on main/master branch without explicit user consent

## Integration

**Required workflow prompts:**
- **using-git-worktrees** - REQUIRED: Instruct the user to set up an isolated workspace before starting
- **writing-plans** - Creates the plan this prompt executes
- **finishing-a-development-branch** - Complete development after all tasks