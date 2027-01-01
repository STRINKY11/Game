# Code 1 — GitHub Actions Agent Setup

The workflow `.github/workflows/ai-team-dispatch.yml` is a manually triggered, review-first agent runner.

## What it does
- Lets an authorized repository user choose Codex or Claude and enter a task.
- Runs the selected provider on a temporary GitHub-hosted runner.
- Gives the agent a read-only GitHub token and a workspace in which it can propose file edits.
- Exports the patch as an artifact.
- A separate job, without provider credentials, applies the patch and opens a pull request.
- Never merges or deploys automatically.

## Required repository secrets
Add only the credential for the provider you intend to run:
- `OPENAI_API_KEY` — OpenAI API key for Codex.
- `ANTHROPIC_API_KEY` — Anthropic API key for Claude.

GitHub path: repository **Settings → Secrets and variables → Actions → New repository secret**.

Never paste API keys into issues, chat, workflow files, commits, or the AI task field. Do not use a personal access token as an AI provider key.

## First run
1. Merge the AI Team foundation pull request into `main` after reviewing it. The workflow will not appear in Actions until the workflow file is on the default branch.
2. Add the relevant provider secret.
3. Open the repository **Actions** tab.
4. Select **Code 1 AI Team Dispatch**, choose a provider, enter a small, low-risk task, and run the workflow.
5. Review the generated pull request and test it before merging.

## Important limits
- GitHub Actions minutes and model/API usage may incur costs depending on account and provider plan.
- This is a one-agent-per-dispatch runner, not yet a persistent multi-agent manager. The role prompts and GitHub PRs are the coordination layer; task delegation and agent-to-agent messaging are future work.
- Claude Code Action and Codex Action versions are pinned to their documented major tags, not immutable commit SHAs. Review upstream action changes and consider pinning full SHAs before production use.
- The workflow uses a read-only token for the model job; only the separate PR job receives repository write permissions.
- Treat generated patches as untrusted until reviewed. Never merge automatically.
