# Code 1 AI Team — Operating Guide

This folder contains the role instructions and coordination templates for the Level 2 semi-autonomous team.

## How to use the team today
1. Start with `AI_TEAM.md` and `AI_HANDOFF.md`.
2. The Project Manager creates a work order from `WORK_ORDER_TEMPLATE.md`.
3. Assign one specialist role to each bounded task. Do not assign two agents to write the same file at the same time.
4. Each agent works from the latest branch and reports files changed, commit/PR, tests actually run, and unresolved risks.
5. QA and a reviewer inspect the result.
6. The owner decides whether to merge or publish.

## Shared communication
- **Task request:** GitHub issue or a completed work order.
- **Agent-to-agent handoff:** work-order comments, PR comments, and GitHub review requests.
- **Project-wide context:** `AI_HANDOFF.md`.
- **Rules and approval limits:** `AI_TEAM.md`.

This is a repository-based message bus. It does not create a private direct chat between Claude, ChatGPT, Codex, or other models.

## Safe branch convention
Use `agent/<role>/<short-task>`, for example:
- `agent/gameplay/fix-tree-collision`
- `agent/qa/tree-collision-regression`
- `agent/world/forest-props`

Submit a pull request to `main` (or to an integration branch if the Project Manager specifies one). Do not merge or deploy without owner approval.

## Agent execution status
The role prompts are ready to be used by compatible AI coding tools. Actual parallel execution requires an external agent runner and the relevant provider credentials/permissions. Never place API keys or personal access tokens in this repository. Use the provider's secret manager or GitHub Actions secrets with least-privilege access.

## Current Code 1 constraints
- Main game entry: `index.html`.
- Preserve the sideways playable view on a portrait-held phone.
- Preserve touch joystick/pointer state through resize and orientation changes.
- Keep gameplay changes focused and mobile-first.
- Read the latest handoff notes before editing.
