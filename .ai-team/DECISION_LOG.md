# Code 1 — AI Team Decision Log

Record decisions that affect multiple roles or future work. The owner is the final decision maker.

## 2027-01-01 — Level 2 semi-autonomous operating model
- **Decision:** Establish specialist AI roles coordinated by a Project Manager.
- **Intended workflow:** Scoped planning, implementation, testing, and review are divided among specialist roles.
- **Approval gates:** Owner approval is required for major design/security/cost changes, merge to `main`, and releases.
- **Communication:** GitHub issues, pull requests, comments, `AI_HANDOFF.md`, and this folder are the shared project record.
- **Initial limitation:** Role prompts and repository conventions do not themselves launch independent AI agents. An external agent runtime/provider integration was originally considered as a separate future phase.

## 2027-01-01 — Zero-budget operating decision
- **Decision:** Do not use paid model APIs, subscriptions, paid hosting, or an automated model runner for the current setup.
- **Current workflow:** Use ChatGPT and Claude app/web free experiences, subject to their usage limits, with GitHub Free for repository coordination. The owner manually passes tasks, files, and results between AI apps.
- **Automation status:** No autonomous agent runtime or AI model execution through GitHub Actions is enabled.
- **Future changes:** Any provider integration, credentials, automation, or cost requires the owner's explicit approval before setup.
- **Scope:** This is a documentation/coordination decision only; it does not authorize changes to game code or merge/release actions.
