# Code 1 — Zero-Budget AI Team Setup

## Current operating model
This project uses a manual, free-tier-friendly workflow. There is no automated model/API runner in this repository.

- Use ChatGPT and Claude through their free app/web experiences, subject to each service's free usage limits.
- Use GitHub Free for source control, issues, branches, handoffs, and pull requests.
- Copy a scoped work order from `WORK_ORDER_TEMPLATE.md` into the AI app you are using.
- Ask the AI to inspect the latest repository files before proposing edits.
- Bring the complete proposed files or patch back to the repository on a feature branch.
- Use a pull request for review. The owner decides whether to merge.

## Important cost notes
- Do not add OpenAI or Anthropic API keys.
- Do not add paid services, subscriptions, or paid hosting.
- Free app usage limits and GitHub plan limits can change; this setup does not guarantee unlimited usage or zero incidental costs.
- GitHub Actions is not used to run AI models in this zero-budget setup.

## Honest capability limits
The specialist role files are instructions, not independent running agents. ChatGPT and Claude do not automatically message each other. The owner or Project Manager manually passes work orders, results, and handoffs between them.

Never paste passwords, API keys, access tokens, or private personal data into prompts or commits.
