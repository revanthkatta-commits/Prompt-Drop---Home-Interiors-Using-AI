# 3D Home Design Studio: the build prompt

Build a walk-through, editable 3D model of your own home in one web page.

## How to use this

1. Open an AI coding tool that can write and run code (I used Claude).
2. Attach a picture of your floor plan.
3. Fill in the "My home" block below.
4. Paste everything from "THE PROMPT" to the end.
5. Build in stages. Test each stage on your phone before asking for the next.

Results differ from run to run and from tool to tool. Expect a few rounds of fixes.

---

## THE PROMPT

You are building me a 3D home design studio: a single self-contained HTML file that I can open on a phone or laptop, walk through, edit and share.

### My home

- Floor plan: attached image
- Ceiling height: [e.g. 9 ft]
- Main door faces: [N / S / E / W]
- Flooring I already have: [e.g. beige tiles]
- Interior budget: [amount and currency]
- Styles I like: [e.g. warm minimal, modern + traditional]
- Rooms that matter most: [e.g. living, kitchen, master bedroom]

Read the plan and list every room with its size, doors and windows. Show me that list and wait for my corrections before you build. Never guess a dimension silently.

### Technology

- One HTML file. Three.js loaded from a CDN with an import map. No build step.
- 1 scene unit = 1 foot.
- Physically based materials, soft shadows, tone mapping, anti-aliasing, gentle bloom for lamps.
- Textures drawn in code (wood grain, tiles, marble, fabric, rugs), so there are no image downloads.
- Sharp on phones: render at the device pixel ratio with a sensible cap, plus a low / medium / high quality setting.

### Stage 1: the shell

- Walls, floors, ceilings, doors and windows exactly as per the plan, including balconies.
- Walk mode at eye height with touch joystick, keyboard and collision.
- Dollhouse mode: orbit the whole home with the roof off.
- Main door that opens, and a guided tour that starts there.
- A time slider from early morning to night: the sun moves, shadows move, the sky changes, lamps switch on after dusk.

### Stage 1b: bring your own plan

- A floor plan editor: upload the plan image, set its scale, trace walls and rooms, add doors and windows, then build in 3D.
- Let me correct any room's measured size, and show which sizes come from a drawing, a guess or my own measurement.
- If AI plan reading is not available where the page runs, say so and keep manual tracing working.

### Stage 2: themes and finishes

- At least five whole-home themes, switched in one tap.
- Paint any wall, with a proper swatch grid.
- False ceilings: cornice, cove, coffered grid, wooden rafters, floating island, slats.
- Kitchen: shutter colour, countertop, backsplash and handles, each with a price per sq ft.
- Bathroom: several wall and floor tile looks.
- Curtains, lights and fans.

### Stage 3: furnishing and building

- A catalogue drawer with thumbnails, sizes and prices: furniture, wardrobes (4 ft, 6 ft, 8 ft sliding), TV unit, kitchen units, appliances, rugs, plants, wall art, mirrors.
- Tap an item, tap the floor or wall to place it. Drag, rotate, duplicate, delete, change fabric and wood colour, undo.
- Modular switchboards that can be hung on any wall.
- Pooja units in several styles (temple, marble arch, jaali, minimal, floating), if I want one.
- Partitions (CNC jaali, fluted glass, wooden slats), arches, niches and wall panels.
- A frame designer for steel or aluminium frames that I can save and place.

### Stage 4: behind the walls

- Separate on/off layers for wiring, plumbing, drill points, gas and AC lines.
- Show complete runs end to end: switchboard to indoor AC to outdoor unit, gas cylinder to hob.
- These are assumed standard routes. Label them clearly on screen as illustrative. Let me upload real site drawings, and never present a guess as actual wiring or plumbing.

### Stage 5: review

- A shopping list and live budget against my limit.
- Design checks: blocked doors, tight walking space, items overlapping, over budget.
- Save my design in the browser, and let me export and import it as a file.

### Rules

- Do not fake features. If a button exists, it works. If something cannot be done, say so.
- Treat walls that may be load-bearing as fixed, and tell me to check with a structural engineer before changing any wall.
- Phone first: bottom-sheet menus, large tap targets, nothing covering the view permanently.
- After each stage, run it, take screenshots from several rooms, look at them, and fix what is wrong before showing me.

Check these in particular: no labels floating in doorways, AC pipes actually reach the outdoor unit, colour swatches display as a grid on a narrow screen, and nothing clips through walls.

Start by reading my floor plan.

---

A working sample built this way is in `index.html` next to this file. It uses a sample 3 BHK layout.
