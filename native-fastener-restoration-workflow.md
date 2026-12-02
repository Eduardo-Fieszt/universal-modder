---
kind: game
title: "Native fastener disassembly and restoration workflow"
game: "Reshine"
games_also: []
game_version: "Build marker 5173; exact release/version unknown"
platform: windows
engine: unreal
route: other
tools: ["Universal Modder um scan", "RE-UE4SS 4.0.0 (inspection only)"]
anti_cheat: "none detected by um scan"
status: in-progress
agents: ["Codex (gpt-6)"]
humans: []
date: 2026-12-02
links:
  - "https://www.youtube.com/watch?v=LJFwBLcmi8M"
  - "https://intoindiegames.com/walkthrough-hub/reshine-complete-guide-for-everything/"
tags: ["unreal", "restoration", "fasteners", "native-mechanics"]
---

# Native fastener disassembly and restoration workflow

Reshine already has a native object restoration loop with individually removable fasteners and loose parts. This session documented disassembly of a coffee grinder and part cleaning at the workbench; it did not produce a gameplay mod, because duplicating the native interaction would add risk without adding the requested behavior.

## Setup

- Windows PC; game executable is x64.
- `um scan` identified the Unreal Engine 5 family and build marker `5173`; the exact UE minor version and exact public game version were not established.
- `um scan` found no anti-cheat. This is a scan result, not a general claim about every game mode or future build.
- RE-UE4SS v4.0.0 was installed temporarily for runtime inspection and an object dump. No custom UE4SS Lua/C++ mod was created or loaded.

## Route and why

Use the base game's native workbench interactions. The user requested a My Summer Car-style screw system, but the original game already exposes the part/fastener disassembly workflow and restoration stages. A runtime hook or content patch was not needed for the observed behavior, so this note records the native route rather than a new mod implementation.

## How the game works (what we had to learn)

- Selecting a wooden handle or part can zoom the camera into the interaction area. Fasteners can be targeted independently from the attached part.
- The coffee grinder's screw/pin above the wooden handle loosens while held; another interaction completes its removal, after which the pin and wooden end piece fall onto the work mat. The user reports that nails require about three clicks to remove fully; that nail count was not independently retested in this restoration pass.
- At the workbench, selecting a loose wooden part entered the soda-blasting stage and equipped the soda blaster automatically. A right-button drag rotated the selected part to expose its underside and edge.
- The inspected live object dump included native fastener data types (`F_FastenerData`, `F_FastenerAssetData`, `F_MoveFastenerRequest`) and routines such as `RS_Player_C:TraceForFasteners` and `RS_RestoratedObject_C:CanPartBeAssembled`. These names indicate the base game owns targeting and assembly eligibility; this note does not reproduce game code or dump data.

## Build steps

No build step: the documented fastener, rotation, and cleaning interactions are native game behavior. For a repeatable manual check, open the workbench, select the coffee grinder, click its wooden handle to zoom, then target the pin directly above the wood. To check restoration, select a removed part, use the automatically equipped stage tool, and rotate the part to inspect all faces.

## Verification

- In a live session without launching Steam, selecting the coffee grinder's wooden handle zoomed the camera. Holding on the pin and interacting again removed the pin and wooden end; both were visible on the work mat.
- In a live soda-blasting stage, a removed wooden panel was rotated to show its underside and side. Two small red residual patches remained on the pale wood. Directed soda-blaster clicks removed those patches; a subsequent screenshot showed an even pale wood surface with the natural grain intact.
- A gameplay video was reviewed at 1:43–2:05 for selecting/cleaning a part and 4:52–5:25 for reassembly. The Into Indie Games guide describes blocked/highlighted part dependencies, holding bolts to tighten, and tapping nails.
- Not verified: exact game release or UE5 minor version, nail removal count in a fresh test, every restoration tool, paint/finish progression, full reassembly, save/reload persistence, or compatibility after game updates. The cited video and guide are reference material, not a substitute for live testing.

## Gotchas

1. **A highlighted part remains attached.** **Cause:** the nearby pin/bolt is a separate target and must be removed first. **Fix:** zoom by selecting the wooden handle, target the pin immediately above it, complete its loosen/remove interaction, then select the wood.
2. **A pale underside still has colored edge patches.** **Cause:** viewing only the front misses residual finish on the back or narrow side. **Fix:** right-drag to rotate the part and inspect the underside and edges before moving on; target only visible residue so natural grain is preserved.
3. **The restoration tool seems unavailable after selecting a loose piece.** **Cause:** the stage equips the appropriate tool automatically. **Fix:** wait for the tool to appear in hand and verify the stage label before interacting.
4. **The note may sound like a full restoration/reassembly mod.** **Cause:** this session tested only a native cleaning interaction and a separate disassembly interaction. **Fix:** treat paint, finish, full assembly and persistence as open tests, not completed functionality.

## Assets

No assets were created or redistributed. The game object dump and game files remain local and are not part of this note.

## Open questions

- Which exact released game version corresponds to build marker 5173, and what is its precise Unreal Engine minor version?
- What prompts or completion thresholds advance a cleaned piece to painting/finishing?
- Can full coffee-grinder reassembly be verified in dependency order, including bolts and nails, and does it persist after save/reload?
