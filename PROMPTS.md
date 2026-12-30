# Prompts from the video

The prompts I send to Claude Code in the prompting video, in the order you see them and word for word. Use the copy button on each one, or change the words to fit your project.

The names, sizes and folders come from my project, so swap in your own.

## Before CLEAR

### 1. The vague one

```text
make a scary room
```

## C: Concise

### 2. Block out the room

```text
Block out one room: floor, four walls, one doorway.
```

Claude found a finished room already in the level and asked what to do with it. I picked this answer:

```text
Replace room in _02
Commit current work first, then delete the old room in _02 and build there
```

Once I'd checked the new room:

```text
Yes, commit the new room to git.
```

## L: Logical

### 3. Ask for a plan first

Sent in plan mode, so Claude plans the work before it changes anything.

```text
We're turning this blockout into an abandoned hospital room. Plan it in this order: 1) walls and floor, with their materials, 2) the bed, 3) the props: two hospital machines and a vase of dead flowers, 4) sunlight through the window. Give me one line per step. Don't change anything yet
```

Its plan added a roof I hadn't asked for, so I pushed back:

```text
Hold off on the roof for now.
```

Then I changed my mind:

```text
Actually, I want you to include the roof. Add it back to the plan.
```

## E: Explicit

### 4. Exact sizes for the room

I sent this one after prompts 5 to 7 had run. The video shows it first because it covers the walls and floor, which are step 1 of the plan.

```text
In the open level, resize this blockout into a hospital room that measures 400 x 600 units inside (4 by 6 meters) with a 300 unit ceiling height. The 400 side runs along X and the 600 side along Y. Center it on X 0, Y 0, with the top of the floor at Z 0. Walls are 20 units thick. Put one doorway, 100 wide and 210 high, in the middle of the 400 unit wall at Y -300. Put one open window, 160 wide and 140 high, with its bottom edge at Z 80, in the 600 unit wall at X 200, centered on Y 180. Build those walls from separate pieces around the openings, so nothing blocks them. Name the pieces Room_Floor, Room_Ceiling and Room_Wall_01 and up, in an Outliner folder named ScaryRoom. Then read back the inside width, length and height, plus the size of both openings, and quote the numbers. Change nothing else.
```

### 5. Step 2: the bed

```text
Do step 2, then stop: Build a hospital bed with a rusty metal frame and dirty mattress, across from the window
```

### 6. Step 3: the props

```text
Do step 3, then stop: Props: heart monitor and IV stand by the bed, bedside table with a vase of dead flowers
```

### 7. Step 4: the sunlight

This one is short because the plan and [SPEC.md](SPEC.md) already say what step 4 is.

```text
Commit and then do step 4.
```

## A: Adaptive

### 8. Vague again, on purpose

```text
in the current level, i want you to make it scarier.
```

### 9. The dark hallway

Sent in a new chat with a reference photo attached: ["Detroit Nursing" by nitram242](https://www.flickr.com/photos/25165196@N08/6950357316).

```text
In the open level, add a dark hallway right outside the doorway, running side to side past the door. Inside it measures 1200 long along X, centered on X 0, 200 wide from Y -320 to Y -520, and 300 high, with the top of its floor at Z 0. Close both ends, and fill in the near side on both sides of the room, so no daylight gets in. Keep the doorway open. Make the walls, floor and ceiling 20 units thick. From /Game/ScaryRoom/Materials, use MI_ScaryRoom_Wall_01 on the walls, MI_ScaryRoom_Ceiling_01 on the ceiling and MI_ScaryRoom_Floor_01 on the floor. Add three PointLights named Hall_Light_01 to Hall_Light_03 at X -400, 0 and 400, all at Y -420, Z 270: Movable, cold white, 250 lumens, attenuation radius 500, casting shadows. Name the other pieces Hall_Floor, Hall_Ceiling and Hall_Wall_01 and up, in an Outliner folder named ScaryRoom_Hallway. Copy one thing from the attached photo: the mess on the floor. Build it from about 20 small, flat Basic Shape pieces along the walls, and keep a clear path at least 120 wide down the middle. Ignore the photo's sunlight and open doors. Read back what you added, by name. Change nothing in the room.
```

### 10. Fix the hallway

```text
Two things are wrong with the hallway in the open level: it's too small, and it isn't dark. Fix both. Size: make the inside 2000 long along X, centered on X 0, and 300 wide, from Y -320 to Y -620. Keep it 300 high, keep both ends closed, and keep the doorway open. Resize and move the Hall_ floor, ceiling and wall pieces you already made instead of adding new ones, and don't stretch the paint or the tiles. Spread the Hall_Debris pieces along both walls to fit the new length, and keep a clear path at least 200 wide down the middle. Darkness: move Hall_Light_01 to Hall_Light_03 to X -700, 0 and 700, all at Y -470, Z 270, and lower each one to 40 lumens. Auto exposure is brightening the hallway, so add one Post Process Volume named Hall_Exposure that covers only the hallway, with Infinite Extent off, and lock its exposure so the dark stays dark. Then take two pictures: one from X -950, Y -470, Z 160, looking down the hallway, and one from inside the room, looking out the door. I want small pools of light with near black between them. If it's still too bright, lower the lights or the exposure and look again, up to three times. Read back the inside size, the brightness of each light and the exposure you locked. Change nothing in the room.
```

When it looked right:

```text
Save the level and commit the changes.
```

### 11. Flickering lights

```text
Create a material named M_ScaryRoom_Flicker in /Game/ScaryRoom/Materials with its Material Domain set to Light Function. Drive its brightness with two Sine nodes at different speeds, so it dips from 1.0 to about 0.2 in a slow, uneven pattern, no more than twice a second. Compile it, save it, and set it as the Light Function Material on Hall_Light_01, Hall_Light_02 and Hall_Light_03. Tell me whether it compiled. Change nothing else.
```

## R: Reflective

### 12. The gurney

```text
In the open level, build one hospital gurney from Basic Shape cubes and cylinders, left sideways across the hallway. It measures 190 long, 70 wide and 75 high, with a flat mattress on top and four legs with small wheels. Center it on X 250, Y -470, with the 190 side running along Y, across the hallway. The wheels rest on the floor with their bottoms at Z 0. From /Game/ScaryRoom/Materials, use MI_ScaryRoom_BedMetal_01 on the frame, legs and wheels, and MI_ScaryRoom_Mattress_01 on the mattress. Attach every piece to one parent actor named Hall_Gurney, in the Outliner folder ScaryRoom_Hallway. Read back its size, its location and its lowest point, and quote the numbers. Change nothing else.
```

### 13. Push back on the gurney

It built exactly what I asked for, and it blocked the hallway. So I said what's wrong, what stays, and how much room the player needs.

```text
The gurney blocks the hallway. The player is 70 units wide and can't walk past it. Keep the gurney as it is, but turn Hall_Gurney so its 190 side runs along X, and center it on X 250, Y -580, along the far wall. Leave at least 200 units clear between the gurney and the wall on the room's side. Read back that clear width and quote it. Change nothing else.
```
