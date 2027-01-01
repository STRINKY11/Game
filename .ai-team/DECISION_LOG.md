# Code 1 — AI Team Decision Log

Record decisions that affect multiple agents or future work. The owner is the final decision maker.

## 2027-01-01 — Level 2 semi-autonomous operating model
- **Decision:** Establish specialist AI roles coordinated by a Project Manager.
- **Autonomy:** Agents may plan, implement within scoped tasks, test, and review independently.
- **Approval gates:** Owner approval is required for major design/security/cost changes, merge to `main`, and releases.
- **Communication:** GitHub issues, pull requests, comments, `AI_HANDOFF.md`, and this folder are the shared coordination layer.
- **Important limitation:** Role prompts and repository conventions do not themselves launch independent AI agents. An external agent runtime/provider integration is a separate implementation phase.
