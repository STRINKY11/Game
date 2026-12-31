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

## New task / message
Write the current task here before starting work. Include the goal, constraints, and acceptance criteria. After completing it, move the result into the handoff log and clear this section.

### 2026-12-31 — Planned feature: private Admin Mode / Object Creator
- Owner wants an object-creation workflow: draw custom objects on a transparent canvas, save them to a personal object library, then place, move, rotate, resize, and delete instances on the map.
- This editor must not be available to ordinary players who have the public game link.
- Agreed direction: a secure account-based admin system, with Supabase Auth for sign-in and Supabase storage/database for the owner's private assets and map edits. This is a plan only; Supabase has not been configured and no credentials or project URL exist in the repository yet.
- Security requirements:
  - Never rely on a hidden button, client-side password, or hardcoded secret as the access control.
  - Do not put Supabase service-role keys or other privileged secrets in browser code.
  - Enforce private asset/map access with server-side authorization and Supabase Row Level Security (RLS); only the owner's authenticated user ID may create/read/update/delete admin assets and edits.
  - Public gameplay may read only the published map data intended for players; public users must not be able to write or access private drafts.
- Implementation sequence:
  1. Owner creates a Supabase project and obtains the project URL and anon/publishable key (never service-role key).
  2. Configure the owner's admin user identity and RLS policies; verify public users cannot access admin data.
  3. Add a minimal login/admin entry point without changing existing gameplay or touch controls.
  4. Build the transparent object drawing canvas and personal asset library.
  5. Add map placement and persistence after the editor is working.
- Collaboration: inspect current repository and coordinate before implementation; do not modify index.html until Supabase project details and access-control design are ready. No credentials should be committed to the repository.
- Status: planned, not implemented. No changes to gameplay have been made for this feature.
