# Simflat — Tokyo Drift Garage

Open `index.html` through any static server (e.g. `python3 -m http.server`) or GitHub Pages. Desktop only.

**Setting:** a three-deck concrete car-park garage on a hillside (L0 at street level, L1 and L2 stepped up by 10 % ramps), ringed by a one-way "Kanjo Street" and a wall of lit towers with neon signs. Starts at night (23:00 on your clock; N skips +1 h, Shift+N returns to live time).

**Controls:** W/S throttle/brake, A/D steer, Space handbrake, T traction control, E/Q shift, M manual/auto, L lights, G look 1/2/3, F city map, C camera, Enter respawn on the deck, Backspace recover. Tilt-to-steer and pedal sliders unchanged. Cars: BMW M140i (default), M6 GT3, Alfa 4C, Ford Bronco.

**New:** tyre smoke and skid marks driven by each wheel's slip; parapets/retaining walls with colliders; painted bays, arrows, level numbers; towers with lit windows; neon blade signs.

**Honest limits:** decks are stepped side-by-side (the height-field cannot hold overlapping floors), so no enclosed multi-storey structure; no parked cars/NPCs; no interiors or weather; neon uses Japanese glyphs that depend on the viewer's system fonts (not verified on real GPUs/fonts); tested only in a software renderer, so real-GPU frame rate is unmeasured; the floor texture is a single shared concrete/asphalt tile.
