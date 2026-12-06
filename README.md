# Makerversity Sound Design

An interactive 3D room-planning tool that helps event organisers explore speaker placement, sound coverage, wall reflections, volume, and predicted attendee experience.

## Installation

### Requirements

- A modern browser with WebGL and Web Audio support
- Git
- An internet connection to load Three.js from the jsDelivr CDN
- Python 3 or Node.js to run a local web server

### Run locally

Clone the repository:

```bash
git clone https://github.com/dnorton94/makerversity-sound-design.git
cd makerversity-sound-design
```

Start a local server with either Python:

```bash
python -m http.server 8000
```

Or Node.js:

```bash
npx serve .
```

For the Python server, open [http://localhost:8000](http://localhost:8000) in your browser. The Node.js command prints the appropriate local address in the terminal.

No package installation or build step is required. The application is contained in `index.html`.

## Features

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
- The output slider uses estimated decibels (60–110 dB) and changes the generated music level, acoustic coverage, and attendee experience together.
- During playback, each person's clothing gently flashes green for good coverage, amber for caution, or red when sound is too weak or too strong. Pausing restores their normal clothing colour.

People are recalculated continuously from their current position, speaker count, distance and direction, interference, reflections, and selected output dB. Multiple speakers are combined rather than averaged, so adding, moving, rotating, or removing a speaker changes the result. The displayed levels are uncalibrated planning estimates—not sound-level-meter readings, hearing-safety certification, or regulatory compliance evidence.

The acoustic view is an illustrative, frequency-scaled model rather than an engineering-grade prediction or SPL measurement.

## License

This project is available under the [MIT License](LICENSE).
