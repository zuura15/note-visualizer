# Note Visualizer

Paste music notes and watch them play as a visual. A standalone, zero-dependency static page (plain HTML/CSS/JS, Web Audio API).

Live page: https://zuura15.github.io/note-visualizer/

## Features
- Four visual modes: Orbital, Falling Keys (Watch and Play Game, lanes A S D F G H J K or tap), Wave Ribbon, Constellation.
- Three synth voices: Marimba, Bell, Synth. Play/Pause (Spacebar when not typing), Restart, Loop, Sound on/off, tempo 60-200 BPM.
- Note syntax: Western notes (`C4`, `D#5`, `Eb3`), durations (`:2`, `/2`, `*2`), rests (`-`, `_`, `.`, `R`, `REST`), chords (`[C4 E4 G4]`, `C4+E4+G4`), solfege (`do re mi`), Sargam (`Sa Ri Ga`, `S R G`, with `'` / `,` for octaves). `|` and `;` are ignored.
- Presets: Twinkle Star, Fur Elise, Sargam Scale, Neon Chords.
- Click a note chip to audition it; click the stage to chime.

Open `index.html` in any modern browser, or serve the folder statically.
