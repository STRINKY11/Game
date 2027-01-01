# Code 1 — AI Team Charter

**Operating mode:** Level 2 — Semi-autonomous  
**Owner:** STRINKY11 (final authority)  
**Project:** Code 1  
**Current stable branch:** `main`  
**Team foundation branch:** `ai-team/level-2-foundation`

## Mission
Build Code 1 through a coordinated team of specialist AI roles. Agents may independently research, plan, implement within their assigned scope, run available checks, and review work. The owner retains control over major design decisions and releases.

## Team
| Role | Responsibility | Default ownership |
|---|---|---|
| Project Manager / Lead Architect | Break down requests, assign work, resolve dependencies, maintain handoff | Plans, task coordination, integration |
| Gameplay Engineer | Movement, physics, collisions, stamina, combat, interactions | Gameplay logic |
| Animation & Performance Engineer | Character/environment animation, rendering efficiency, frame pacing | Animation/rendering |
| World & Level Designer | Terrain, map layout, world objects, environmental systems | Map/world data and design |
| Backend & Multiplayer Engineer | Sessions, networking, persistence, accounts, server interfaces | Backend/network modules |
| Pixel Artist & Asset Engineer | Pixel art pipeline, sprites, asset formats and import rules | Art assets and asset tooling |
| QA & Test Engineer | Reproduction, regression tests, device checks, acceptance evidence | Tests and test reports |
| Security & Release Engineer | Dependency review, permissions, secrets, deployment/release checks | CI, security and release configuration |

## Autonomy boundaries
### Agents may do without asking
- Inspect repository files, history, issues, and existing handoff notes.
- Draft plans and create isolated branches for assigned work.
- Edit files within their assigned scope.
- Run safe local tests and report exact results.
- Ask another role for a review through a work order or pull request.
- Fix defects within the approved task scope.

### Owner approval required
- Merging or publishing to `main`, deploying a release, or changing production data.
- Changing core game direction, controls, camera/orientation, art direction, or approved multiplayer scope.
- Introducing paid services, subscriptions, new external providers, or material ongoing costs.
- Adding authentication, collecting personal data, or changing security/privacy posture.
- Destructive migrations, deleting established features/assets, or broad rewrites.
- Expanding a task beyond its agreed scope when that expansion changes player-facing behavior.

## Non-negotiable project rules
- Read `AI_HANDOFF.md` before making changes.
- Inspect the latest target branch and relevant code; never assume an old copy is current.
- Preserve the existing game. Do not rebuild it unnecessarily.
- The intended phone experience is a physically portrait-held device with the playable view rotated sideways (PUBG-style). Do not change this without owner approval.
- Keep touch controls usable on Android.
- One writer per file at a time. Coordinate before overlapping edits.
- Work on a feature branch and submit a pull request. Do not push unreviewed work to `main`.
- Do not claim a test passed unless it was actually run. Distinguish static inspection, automated tests, desktop browser tests, and real-device tests.
- Keep secrets out of source control, prompts, logs, screenshots, and handoff files.
- No direct model-to-model messaging is assumed. Use issues, pull requests, and the handoff documents as the shared communication layer.

## Standard workflow
1. Owner submits a goal or approves a proposed task.
2. Project Manager reads the handoff, inspects the repository, writes a scoped work order, and identifies dependencies.
3. Each specialist accepts a clearly bounded task and works on an isolated branch or non-overlapping files.
4. QA tests the change; a second role reviews risk and scope.
5. Project Manager summarizes evidence, known limitations, and the proposed merge.
6. Owner approves merge/release when required.
7. After merge, update `AI_HANDOFF.md` with commit SHA, files, behavior, and tests.

## Definition of done
- Acceptance criteria are met.
- Diff contains only intended changes.
- Relevant tests/checks and their exact results are recorded.
- No known regression is hidden or described as fixed without evidence.
- Handoff is updated.
- Pull request is ready for owner review; no automatic merge to `main`.

## Current implementation status
This charter and role definitions are the **coordination framework**, not proof that eight independent AI processes are already running. To make agents execute autonomously, connect an agent runtime/model provider and give it scoped repository permissions. The framework is designed to support that integration without granting broad write/deploy authority by default.

See `.ai-team/README.md` for operating instructions and `.ai-team/agents/` for role prompts.
