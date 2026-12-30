# Claude's plan for the hospital room

This is the first plan Claude wrote after prompt 3 in [PROMPTS.md](PROMPTS.md), word for word.

**What changed before I accepted it:** I had Claude take the roof out, then put it back. The accepted plan has the same four steps. It adds a size for the roof (440 x 640, 20 thick, underside at Z 300) and a sun angle of about 20 degrees.

---

# Plan: abandoned hospital room

## Context
`L_ScaryRoom_02` holds a plain 400 x 600 cube blockout (commit `10cadc5`). This turns it into the abandoned hospital room in SPEC.md, in the order you gave.

## Steps
1. **Walls and floor:** cut a window into `Wall_Right`, add a ceiling, then make and apply peeling-paint and stained-tile materials.
2. **Bed:** build a hospital bed with a rusty metal frame and a dirty mattress, its head against `Wall_Left`, across from the window.
3. **Props:** add a heart monitor and an IV stand beside the bed, and a bedside table with a vase of dead flowers.
4. **Sunlight:** add a low sun angled through the window onto the bed, plus a dim sky light so the corners aren't pure black.

## Choices I made
- **Ceiling and window go in step 1.** The spec has both, and without a ceiling the sun would come in over the walls.
- **Window:** 140 wide x 120 high, bottom edge at Z 90, centred at Y 140 in line with the bed.
- **Bed:** about 200 x 90, at Y 95 to 185. That keeps it clear of the player start and leaves space to walk around it.
- **The two machines** are the heart monitor and IV stand from SPEC.md.
- **New materials:** `M_ScaryRoom_Wall` and `M_ScaryRoom_Floor`, with `MI_` instances, in `/Game/ScaryRoom/Materials/`. The existing `M_Grime` only blends two colors, so it can't show peeling edges or tile lines.
- **Reused:** `MI_Grime_Metal`, `MI_Grime_Cloth` and `MI_Grime_Wood` for the props, unchanged. `L_ScaryRoom` was built with them.
- **Shapes:** Basic Shapes only. No new plugins, Blueprints or C++.

## What changes
- `/Game/Maps/L_ScaryRoom_02`, through the editor tools
- New materials in `/Game/ScaryRoom/Materials/`

## Checks
- **After each step:** read back names, positions and sizes, take a picture, save, then stop so you can look and commit.
- **Step 1:** the inside still reads 400 x 600 x 300, and the materials compile without errors.
- **Steps 2 and 3:** the lowest point of the bed, monitor and IV stand is at Z 0. The player capsule (42 x 96) fits through the doorway and around the bed's open sides.
- **Step 4:** a line traced from the mattress toward the sun leaves through the window, and a lit picture shows sun on the bed.
- **At the end:** walk the room in Play mode and check the Output Log for new errors.
