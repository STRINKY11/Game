# Code 1 AI Team — Operating Guide

This folder contains role instructions and coordination templates for the Level 2 semi-autonomous team.

## How the team operates today

This is a **manual, zero-budget coordination workflow**, not a set of autonomous agents running in the background.

1. Start with `AI_TEAM.md` and the latest `AI_HANDOFF.md`.
2. The owner or Project Manager creates a scoped work order from `WORK_ORDER_TEMPLATE.md`.
3. Copy that work order into the chosen AI app (for example, ChatGPT Free or Claude Free), subject to its free usage limits.
4. Give each AI a bounded specialist role. The owner manually passes relevant files, instructions, and results between AI apps.
5. Bring proposed changes back to a feature branch and review the diff.
6. Run the available checks and record what was actually tested.
7. The owner decides whether to merge or publish.

Do not assume that assigning a role starts a separate process. Role files are prompts/instructions; they do not execute themselves.

## Shared communication

- **Task request:** GitHub issue or completed work order.
- **AI-to-AI handoff:** the owner manually copies work orders, results, and relevant context between apps.
- **Repository record:** work-order comments, PR comments, and `AI_HANDOFF.md`.
- **Rules and approval limits:** `AI_TEAM.md`.

GitHub provides a shared project record, not automatic private messaging between Claude, ChatGPT, Codex, or other models.

## Safe branch convention

Use `agent/<role>/<short-task>`, for example:
- `agent/gameplay/fix-tree-collision`
- `agent/qa/tree-collision-regression`
- `agent/world/forest-props`

Submit a pull request to `main` (or to an integration branch if the owner specifies one). Do not merge or deploy without owner approval.

## Automation status and costs

- No AI model/API runner is enabled in this repository.
- Do not add OpenAI or Anthropic API keys, paid subscriptions, paid hosting, or other paid services.
- GitHub Actions is not used to run AI models in the current zero-budget setup.
- Any future agent runtime, provider credentials, automation, or new cost requires the owner's explicit approval first.
- Never place passwords, API keys, personal access tokens, or private personal data in this repository.

## Current Code 1 constraints

- Main game entry: `index.html`.
- Preserve the sideways playable view on a portrait-held phone.
- Preserve touch joystick/pointer state through resize and orientation changes.
- Keep gameplay changes focused and mobile-first.
- Read the latest handoff notes before editing.
