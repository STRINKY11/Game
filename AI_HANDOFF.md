# Code 1 — AI Handoff

This file is the shared coordination point for AI assistants working on **Code 1** in this repository.

## Project rules
- The project is named **Code 1**.
- Make changes in the existing project; do not rebuild or replace it unnecessarily.
- Preserve working gameplay, controls, character art, dialogue, and visual decisions unless the task explicitly asks to change them.
- The game is intended to be played with the phone physically held in portrait while the playable view is rotated sideways (PUBG-style). Do not switch it to ordinary landscape or a portrait-oriented game layout.
- The user works mainly from an Android phone. Keep controls touch-friendly.
- Do not add debug overlays or unrelated features unless requested.
- Be precise about what changed. Never claim something was tested unless it actually was.

## Collaboration protocol
1. **Before editing:** read this file and inspect the latest commit and relevant current code. Do not rely on an old local copy or old chat context.
2. **One writer at a time:** avoid simultaneous edits to the same file. If another assistant has an unfinished change, coordinate through this file or ask the user before overwriting it.
3. **Keep changes focused:** edit only what the assigned task requires. Preserve unrelated work from other assistants.
4. **After editing:** commit the change and update the handoff below with the commit SHA, files changed, purpose, and tests performed.
5. **Review before follow-up:** the next assistant should inspect the actual diff and current code before making another change.
6. **No direct model-to-model messaging is assumed.** This repository file is the shared message board; the user may also relay messages.

## Current project notes
- Main game file: `index.html`.
- Touch joystick and orientation/fullscreen behavior are sensitive: avoid resetting active pointer/touch state during resize or orientation changes.
- The sideways playable viewport and portrait physical-device orientation are intentional.
- Preserve the existing character and animation style unless a task specifically requests character changes.

## Handoff log

### 2026-12-31 — Joystick/orientation update
- Latest known project commit when this note was created: `7de427d0da183d7383b29153612909d94ba7a06d`.
- The latest update changed resize handling to avoid unnecessary touch-state resets, moved the fullscreen/orientation request away from joystick pointer-down, and adjusted map-edge position clamping.
- These changes were committed by another assistant. Inspect the current diff and test on a real touch device before modifying this area again.
- Tests: not independently verified by the assistant creating this handoff.

### 2026-12-31 — Claude: today's changes
- Files changed: `index.html` only.
- Already in the repository (by commit `7de427d`):
  - New jointed character model: walk, jog, sprint, jump, crouch, slide, brake, face-down fall.
  - Three stick zones: walk inside the circle, jog in a hidden ring, sprint beyond it after a short momentum build. Skid only after a real sprint.
  - The older sprint frames are kept in the code but unused, at the owner's request.
  - Removed the map-edge clamp that froze the character when moving right or down. The plain now has no walls.
  - Removed horizontal direction snapping. Fullscreen request now happens on finger lift.
- NOT yet in the repository when this note was written (waiting for the owner to upload):
  - High-detail model for the character inspect window only (`hdModel`, `hdRender`, `drawCharacterInspect`). The in-world model is unchanged.
- Tests: headless desktop browser emulation only, not a real phone. The inspect model was checked there from four angles.

### 2026-12-31 — Object Editor v1 (offline, export-based)
- Owner approved the simpler approach instead of Supabase-first.
- Architecture:
  - Build a standalone editor page/file that the owner keeps locally; do not publish the editor with the public game.
  - The editor works offline and keeps drafts/assets in the browser on the owner's device, with explicit JSON export/import backups.
  - The editor supports drawing custom objects on a transparent canvas, naming/saving reusable objects, and placing, moving, rotating, resizing, and deleting instances on a 2400×2400 world map.
  - Export a portable map JSON file (and any required asset data) for publication. The owner manually uploads the exported map file to this repository; the public game reads only the published map file.
  - No login/server/Supabase is required for v1. Public players cannot publish edits because the editor only exports a local file and the game has no public write endpoint. The local editor file itself must remain outside the public game deployment.
- Preserve existing gameplay, camera, joystick, orientation, and character code. Integrate map rendering into the existing world draw pass only.
- Keep the map format plain and documented so a future Supabase migration can preserve drawings and placements.
- Initial implementation committed:
  - `index.html` now loads `./map.json` and renders the exported strokes in the existing world draw pass, before the player. It does not alter movement, camera, controls, or character rendering.
  - `map.json` exists as an empty v1 map with a 2400×2400 world.
  - A standalone local editor file was generated for the owner: `Code1_Object_Editor.html`. It is not committed to the public game repository. It supports freehand drawing, brush color/size, undo/clear, named reusable objects, placement and dragging, rotation, scale, deletion, local draft persistence, import, map export, and full editor backup export.
  - Map format: `{version:1, world:{width:2400,height:2400}, objects:[{id,objectId,name,strokes,x,y,rotation,scale}]}`; strokes contain color, size, and 400×400 canvas point pairs.
  - Owner publishes by exporting `map.json` from the local editor and uploading it to the repository root.
- Commits:
  - Game map renderer: `681b45370c4c154b860f2920a85c55901bf8e329`.
  - Empty published map: `037fc606af5383b80defc9a22b0f2292b2f607a4`.
- Tests: editor JavaScript passed `node --check`. No real-device/browser gameplay test has been performed yet.
- Status: first build committed; needs owner-side phone testing and any UI/interaction fixes.

### 2027-01-01 — Owner's long-term game vision
- The owner wants Code 1 to evolve into an **online open-world action RPG with MMO elements**, rather than a traditional MMORPG.
- Core pillars described so far:
  - Exploration of a large world.
  - Personal quests and a storyline.
  - A substantial loot system ("a lot" of loot is a major part of the vision).
  - Online player interaction: players should be able to help one another, kill one another, and fight monsters together.
  - PvE monster combat and PvP are both part of the intended direction.
- Guilds are not planned for now; do not prioritize or build guild systems unless the owner asks later.
- The owner has not yet decided the exact world-instancing model, PvP rules/safe zones/consequences, or how personal storylines relate to shared story/world events. Do not assume answers.
- This is a long-term design direction, not a request to immediately implement multiplayer or add a backend. Do not introduce Supabase, paid hosting, or server infrastructure without a concrete implementation plan and owner approval.
- Technical guidance: preserve the existing browser-based HTML/JavaScript game and its mobile controls. Design future gameplay systems so online functionality can be added incrementally, without prematurely rewriting the current game. GitHub hosts the frontend but is not itself a real-time multiplayer game server; any future online architecture must account for that.
- Suggested future planning topics (not yet approved implementation tasks): world/session structure, authoritative player movement and combat, persistence for characters/inventory/quests, loot generation, cooperative PvE, PvP rules, and hosting/costs.
- No game code was changed as part of this vision update.

### 2027-01-01 — Initial two-player co-op scope clarification
- The owner's first multiplayer target is **two players maximum**, not a large MMO server or a crowded shared world.
- The game must remain fully playable as a **single-player game**.
- A second player is optional. When two players join, the core single-player game should remain essentially unchanged; the main addition is that the two players can **cooperate**.
- Design the initial multiplayer mode around two-player co-op: both players can explore and play together, help each other, and cooperate against monsters / PvE challenges.
- Do not assume PvP, competitive modes, guilds, trading, public lobbies, or support for more than two players are part of this initial scope. These remain future possibilities only if the owner later asks for them.
- Keep the single-player experience as the baseline. Multiplayer should be an additive co-op layer, not a redesign of the game.
- No multiplayer implementation is authorized by this clarification alone; this records the intended scope for future planning.

### 2027-01-01 — Grok takes over development (Black Shore RPG)
- Assistant: Grok (xAI)
- Owner confirmed this assistant is now the active game developer. Owner is designer/decision-maker; assistant handles programming.
- Owner's preferred game name: **Black Shore RPG** (repository / handoff still historically titled "Code 1").
- Latest known live commit on `main` when this note was written: `33cc4d1f947d1529df20e68dcd128a7b4a2d934d` ("Double stamina, strengthen moving fog, simplify crouch icon").
- Workflow required by owner:
  - One meaningful change at a time.
  - Always deliver a **complete playable HTML file** for phone testing (do not give scattered snippets).
  - Keep experimental versions separate from the live GitHub Pages build; never overwrite live without explicit owner approval.
  - Optimize for Android mobile (Redmi K80); preserve portrait-device / sideways-playable layout.
  - Preserve existing character art, animations, and working features unless owner requests a change.
- Current experimental work (NOT yet in the repository — local test HTML only):
  - Tree root collision: increased solid radius to match the wide root mound in the tree art (`KINDS.tree.r` → 54), larger player collision radius, movement/dodge sub-steps to reduce tunneling, dodge-into-solid stops as a headbutt.
  - Owner reported still being able to walk through trees after the first attempt; a stronger root radius + sub-stepping version was provided for retest. Awaiting owner confirmation before any GitHub commit.
- Active priority from owner: physics / collision foundation (obstacles, solid roots, no tunneling, dodge blocked by solids).
- Do not implement multiplayer, backend, or major new systems without owner approval. Two-player co-op remains a future scope note only.
- Tests: not yet verified on a real phone by this assistant. Owner is the tester.

### 2027-01-01 — Tree collision and buried roots published
- Owner approved publishing the current collision version to `main`.
- Files changed: `index.html` only.
- Changes:
  - Increased tree solid-root radius from 40 to 54 world units.
  - Added short collision-tested movement substeps for normal movement and dodge movement to reduce tunneling through solid objects.
  - A dodge that hits a solid obstacle now stops at the impact point, triggers a strong impact response, and does not continue sliding through the obstacle.
  - Added a small soil-colored cover at tree bases to hide the exposed outer root flare and make the roots appear buried.
- Commits:
  - Main implementation: `a116ae9232f72bd80adde7d4768db499914c8765`.
  - Follow-up dodge-stop correction: `1bcbaeb8e3a1dbf39a4696435f310deeb7119874`.
- Tests: code was inspected and the expected replacement blocks were confirmed before committing. No browser automation or real-phone test was performed; owner should verify tree collision, dodge impact, and the tree-base appearance on device.
- Status: published to `main`; owner testing feedback is still needed before further tuning.

## New task / message
### 2027-01-01 — Pixel-art drawing grid as Code 1 assets (proposal; not yet approved for implementation)
- The owner asked whether drawings made on a phone pixel grid can be used in the game. Yes: drawings can be exported as transparent PNG assets and imported into Code 1 as reusable game art.
- Proposed workflow: draw on the grid → export a transparent PNG → import it into the local object editor → place/scale/rotate the object in the world → assign an appropriate collision hitbox when needed.
- Desired capability to discuss: **pixel-perfect drawing**, where each grid square maps to one actual pixel in the exported asset, so the owner can create pixel art directly from the phone.
- Keep this as a proposal for now. Do not modify the editor or game until the owner confirms the intended pixel-grid/export behavior and the current editor's capabilities have been inspected.
- Acceptance questions: confirm whether each grid cell should be one exported pixel; confirm desired export format (transparent PNG is the suggested default); confirm how the drawn asset should be imported into the existing offline object editor.


### 2027-01-01 — Level 2 AI team foundation
- Owner selected **Level 2 — Semi-autonomous** for the Code 1 AI company.
- Added `AI_TEAM.md` defining the owner approval gates, specialist roles, workflow, and definition of done.
- Added `.ai-team/agents/` role prompts for Project Manager, Gameplay, Animation/Performance, World Design, Backend/Multiplayer, Pixel Art/Assets, QA, and Security/Release.
- Added work-order template, operating guide, and decision log.
- Work is isolated on branch `ai-team/level-2-foundation`; no game source files were changed and nothing was merged to `main`.
- Important: these documents establish the coordination protocol but do not by themselves launch independent AI processes. A provider/runtime integration is the next phase.


### 2027-01-01 — Cloud AI worker runner scaffold
- Added `.github/workflows/ai-team-dispatch.yml`: manually triggered GitHub Actions workflow with Codex/Claude provider selection and task input.
- Model job has read-only GitHub token permissions and uploads a proposed patch artifact; a separate job with write permissions applies it and opens a review-only PR.
- Added `.ai-team/GITHUB_ACTIONS_SETUP.md` with secret setup and first-run instructions.
- Required provider secrets: `OPENAI_API_KEY` for Codex and/or `ANTHROPIC_API_KEY` for Claude. No credentials have been added.
- Workflow becomes available in the Actions tab only after this branch is reviewed and merged into `main`.
- This is a one-agent-per-run cloud runner, not yet persistent autonomous multi-agent orchestration. No automatic merge or deployment.


### 2027-01-01 — Zero-budget correction to AI team setup
- Owner confirmed that Code 1 must not require paid API usage or subscriptions.
- Removed `.github/workflows/ai-team-dispatch.yml`, which required OpenAI/Anthropic API credentials and could incur model/API charges.
- Rewrote `.ai-team/GITHUB_ACTIONS_SETUP.md` as a manual, free-tier-friendly workflow using the ChatGPT and Claude apps plus GitHub branches, issues, and pull requests.
- No API keys or paid services are required by this revised foundation. Free service limits still apply; unlimited use is not promised.
- The specialist roles remain coordination instructions, not independently running agents. Human handoffs between AI apps are required.
- No game source files were changed. Nothing was merged to `main`.


### 2027-01-01 — Claude: tree roots, dodge impact, punch (uploaded by owner)
- Claude is the developer for this work; the owner is designer and decision-maker.
- Live commit: `9329f92` ("Add files via upload"). `index.html` only.
- Tree collision now follows the visible roots (`TREE_ROOTS`, mirrored for flipped trees). Movement and dodges are checked in short steps (`moveHero`). Trees sort at mid-root height.
- Restored: a dodge into something solid stops with a hard impact.
- New: one clumsy amateur punch (PUNCH button above Dodge, F key), 8 directions including proper up and down punches, straight arm at full reach, 8 stamina. Hitting a tree or its roots makes him shake a sore hand.
- The older `feature/first-punch` branch was not used.
- Tests: desktop browser simulation only. No phone test results recorded.

### 2027-01-01 — Slime, first enemy (design only, NOT in the game)
- Owner's brief: weakest starter enemy, absolute level 1, grey, cute and creepy, dauntless, mindless little chunk of slime.
- Owner chose design 1, "Blank": plain lopsided grey dome with two tiny dot eyes.
- Movement sprite sheet made: 8 directions, 6 frames each, 24x18 per frame. Row order: down, down-left, left, up-left, up, up-right, right, down-right. The file `slime-sheet.png` is not in the repository.
- Owner wants an ultra-realistic approach: punches do not kill it, and players should struggle.
- Open question: how it dies. Claude suggested throwing dry dirt or ash on it, then stomping. Not yet approved.
- Still to design: how it notices and attacks the player. Do not add it to the game until the owner says so.

### 2027-01-01 — Punch sound effects requirement (requested; not yet implemented)
- Add a short, subtle **swing/whoosh** sound when a punch begins.
- Add a distinct **impact** sound only when the active hit window connects with a valid target. A miss must not play the impact sound.
- Use original/generated sounds or clearly licensed free assets (prefer CC0); record asset source and license. No paid assets, subscriptions, or APIs.
- Keep audio files small and playback lightweight for Android/mobile browsers.
- Respect browser audio restrictions: initialize/resume audio only after a user gesture and fail gracefully if audio is unavailable.
- Keep sound timing synchronized with the punch animation and active hit window. Avoid unrelated audio/settings redesign.
- QA must test sound enabled/disabled, repeated taps, misses versus confirmed hits, and mobile browser behavior.
- This is a work requirement only; do not claim sound effects are implemented until assets and trigger logic are committed and tested.
