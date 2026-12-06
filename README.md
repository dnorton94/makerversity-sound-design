# Four-wall 3D room

Open `index.html` in a modern browser. It shows an empty, isometric room with four full-height interactive walls. The scene uses Three.js from a CDN, so an internet connection is needed on first load.

- Scroll to zoom
- Drag to rotate around the room
- Click any wall to toggle it between opaque and transparent
- Add DJ decks or speakers from the bottom toolbar
- Select equipment, rotate it in 22.5° steps, or remove it
- Drag equipment across the floor; the four walls constrain its movement
- Add 3D people from the toolbar
- Equipment and people have collision boundaries, so they cannot overlap or pass through one another
- Play or pause the generated music from the toolbar
- Speaker positions drive a simple coverage map: green is reasonably even, amber needs attention, and red is likely too quiet or too loud. Speaker interference and first-order wall reflections are included underneath.
- Speakers use a front-facing cardioid-style pattern: strong coverage in front, reduced coverage at the sides, and limited sound behind. The green arrow marks the front, and rotating a speaker rotates its coverage.
- The volume slider changes the generated music level, acoustic coverage, and attendee experience together.
- During playback, each person's clothing gently flashes green for good coverage, amber for caution, or red when sound is too weak or too strong. Pausing restores their normal clothing colour.

The acoustic view is an illustrative, frequency-scaled model rather than an engineering-grade prediction or SPL measurement.
