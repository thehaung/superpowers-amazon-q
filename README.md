# Superpowers for Amazon Q

This project provides a compatible version of the [obra/superpowers](https://github.com/obra/superpowers) skills for use with **Amazon Q** (IDE extensions for IntelliJ IDEA, VS Code, etc.).

It is specifically designed for **Corporate Environments** where the Amazon Q CLI and MCP (Model Context Protocol) functionalities may be disabled by administrators.

## 🚀 The Goal

Enable high-discipline AI engineering workflows (TDD, Systematic Debugging, Iterative Development) within the standard Amazon Q chat interface by converting interactive "skills" into static, highly-contextual "prompts."

## 🏗️ Architecture

To comply with how Amazon Q loads custom prompts, this project uses a specific structure:

1.  **Flat Prompts (Root Directory)**: All skills are converted into individual `.md` files (e.g., `brainstorming.md`, `test-driven-development.md`).
2.  **Unified Scripts Folder**: All supporting scripts, templates, and sub-prompts are organized in a `scripts/` directory, sub-categorized by skill.
3.  **Absolute Path Referencing**: All prompts are hardcoded to reference scripts at the absolute path: `$HOME/.aws/.amazonq/prompts/scripts/`.
4.  **Tool-to-Context Adaptation**: Interactive tool calls (like `Skill`, `TodoWrite`, `run_shell_command`) have been rewritten into instructions for Amazon Q to use `@workspace`, IDE terminal, or user-guided actions.

## 📥 Installation

Since you are moving these from a personal device to a corporate device, follow these steps:

1.  **Prompts**: Copy all `.md` files from the root of this project to:
    `$HOME/.aws/.amazonq/prompts/`
2.  **Scripts**: Copy the entire `scripts/` directory to:
    `$HOME/.aws/.amazonq/prompts/scripts/`

## 🛠️ Usage

Once the files are in place, you can invoke these "Superpowers" in your Amazon Q chat:

*   **Load a Skill**: Ask Amazon Q to "Read the `brainstorming.md` prompt from my custom prompts" or ensure it is indexed in your `@workspace`.
*   **Follow the Workflow**: The prompts will guide you through the RED-GREEN-REFACTOR cycle, systematic root-cause analysis, or multi-step implementation plans.
*   **Access Templates**: When a prompt mentions a script or template (e.g., the `code-reviewer.md`), Amazon Q will know the absolute path to look for it.

## 🧠 Adapted Skills

*   **Brainstorming**: Turn ideas into specs with a visual companion.
*   **Test-Driven Development**: The "Iron Law" of no production code without a failing test.
*   **Iterative Development**: (Adapted from Subagent-Driven Development) A sequential two-stage review process (Spec Compliance → Code Quality).
*   **Systematic Debugging**: Root-cause investigation before any fix attempts.
*   **Executing Plans**: Sequential execution of implementation plans with checkpoints.
*   **Requesting Code Review**: Using a standardized template for AI-driven reviews.
*   **Finishing a Development Branch**: Structured options for merging, PRs, or cleanup.

## ⚖️ License

Derived from the original Superpowers project. Follows the same licensing and ethical guidelines for high-integrity AI engineering.