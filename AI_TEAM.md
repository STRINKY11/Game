# Code 1 — AI Team Charter

**Operating mode:** Level 2 — Semi-autonomous  
**Owner:** STRINKY11 (final authority)  
**Project:** Code 1  
**Current stable branch:** `main`  
**Team foundation branch:** `ai-team/level-2-foundation`

## Mission
Build Code 1 through a coordinated team of specialist AI roles. **Current mode is manual and zero-budget:** role files are instructions used in ChatGPT/Claude free app experiences, and the owner manually passes work orders, files, and results between them. They are not independent background processes and do not automatically communicate. The owner retains control over major design decisions and releases.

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
### Within an approved task, the AI role may propose
- Inspections of repository files, history, issues, and existing handoff notes.
- Scoped plans and isolated feature branches.
- Edits limited to the assigned files and scope.
- Safe tests, with exact results and limitations reported.
- Requests for another role to review through a work order or pull request.
- In-scope defect fixes.

In the current workflow, these are actions the AI can help the owner carry out; they are not evidence of autonomous background execution or independent repository permissions.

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
This charter and role definitions are a **manual coordination framework**, not proof that eight independent AI processes are running. The current setup uses free app experiences and manual handoffs; there is no model API runner, autonomous agent runtime, or automated model execution in GitHub Actions. Any future runtime, provider credentials, automation, or paid service requires the owner's explicit approval before setup.

See `.ai-team/README.md` for operating instructions and `.ai-team/agents/` for role prompts.
