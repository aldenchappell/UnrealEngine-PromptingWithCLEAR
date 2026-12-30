# SPEC: Abandoned hospital room

Last updated: 2026-12-27

## Goal
The player can walk around an abandoned hospital room, lit by the sun coming through its window.

## Why
It's the first horror room for this series, and the next video rebuilds its props in Blender.

## In scope
- One room, 4 x 6 meters (400 x 600 units) with a 3 meter ceiling (300 units), one doorway and one window
- Peeling paint on the walls and ceiling, stained tile on the floor
- One hospital bed with a rusty metal frame, across from the window
- A heart monitor and an IV stand beside the bed
- Flowers on a bedside table
- Natural sunlight through the window, landing on the bed
- Anything else my prompt asks for
- One dark hallway right outside the doorway, with slow flickering lights

## Out of scope (don't build these yet)
- C++, new Blueprints, enemies and jump scares
- Sound, menus and a working door
- Final models: simple shapes are fine for now

## Where things live
- Level: work in whichever level is open. In /Game/Maps/, L_ScaryRoom_02 is the real room and L_ScaryRoom_03 is a test copy.
- C++: Source/UnrealEngineClaude/ (no changes for this)
- Blueprints: /Game/StarterContent/ThirdPerson/Blueprints/ (the player, no changes for this)
- Assets: /Game/ScaryRoom/, with materials in /Game/ScaryRoom/Materials/

## Rules for this feature
- Build only the part my prompt asks for. This file is the plan, not a list to build all at once.
- Use Basic Shapes and what's already in the project. No new plugins.
- Name new assets the way CLAUDE.md says, like M_ScaryRoom_Wall and MI_ScaryRoom_Wall_01.
- If my prompt leaves out a detail, choose one yourself, keep going, and tell me what you chose.

## Done when (acceptance test)
- [ ] The room reads back as 400 x 600 units inside, 300 high.
- [ ] The bed, heart monitor and IV stand rest on the floor, with their lowest points at Z 0.
- [ ] Sunlight from the window lands on the bed.
- [ ] In PIE, the player fits through the doorway and can walk around the bed.
- [ ] No new errors in the Output Log.
- [ ] The hallway outside the door is dark, with three slow flickering lights.

## Notes and decisions
- 2026-12-27: Built one step at a time: walls and floor, the bed, the props, then the light.
