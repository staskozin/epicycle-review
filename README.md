# Epicycle Review

An architectural code-review skill for ChatGPT, Codex and other agents that support Agent Skills. It looks for compensating patches ("epicycles"), misplaced responsibilities, flawed domain models, redundant state and avoidable complexity.

## Approach

The goal is not to eliminate conditionals or maximize abstraction. It is to identify the rule or invariant that makes a whole class of defects possible, then propose the smallest justified change to the model. Tests verify the implementation; they do not replace an explanation of the root cause.

Following Peter Naur's theory-building view, the review first reconstructs a provisional theory of the relevant program: its purpose, domain rules, rationale and ownership. It distinguishes implementation defects from failures of the model, and asks whether changes fit or revise that theory rather than patching symptoms. Source and tests cannot fully recover the maintainers' tacit understanding; uncertain assumptions are made explicit.

When clarification is needed, the reviewer first shares a concise working model and asks only what could change the current decision. Questions about specific fixes or migration come after the diagnosis. The reviewer waits for your reply before drawing the affected conclusion or recommending a fix, and can report independent findings in the meantime. In a single-pass review, unresolved assumptions and their consequences are stated explicitly.

The review is read-only by default and prioritizes evidence-backed findings, explicit assumptions, concrete failure scenarios and behavior-preserving refactoring plans.

## Usage

Use the skill in a compatible agent, or provide `skills/architecture-review/SKILL.md` and its references as instructions alongside your code. Repository access depends on the host's available tools.

Example prompts:

- Review this repository for architectural epicycles and propose targeted refactorings.
- Does this pull request fix the root cause or add another compensating patch?
- Explain which property of the current model makes this bug possible.

## Source layout

- `plugin.json`: portable plugin manifest
- `.codex-plugin/plugin.json`: compatibility manifest
- `skills/architecture-review/SKILL.md`: review workflow
- `skills/architecture-review/references/principles.md`: principles and illustrative examples
- `assets/icon.svg`: plugin icon

This repository holds the plugin source. Changes to the repository must be packaged and released separately to update an installed ChatGPT plugin; there is no automatic synchronization configured.

## Inspiration

- Peter Naur, *Programming as Theory Building* (1985).
- Nolan Lawson, [You can just choose how many bugs you want now](https://nolanlawson.com/2026/08/16/you-can-just-choose-how-many-bugs-you-want-now/).
- Ilya Birman, «Баги из-за плохого устройства кода и объяснительное программирование» (Telegram essay).

This is an independent project, not endorsed by the authors.
