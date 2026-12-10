# Bendy and the Ink Machine: The Lost Chapters

A chapter-based BATIM fangame prototype blending classic cartoon horror with BATDR-style atmosphere. Explore the animation studio, uncover its secrets, and survive what the ink has become.

## Play

Enable GitHub Pages for this repository (Settings → Pages → Deploy from a branch → `main` / root).

The current Chapter 1 prototype uses a real-time **Three.js 3D scene** with a first-person camera. The 3D engine is loaded from jsDelivr, so an internet connection is required when playing.

## Current build

- Real 3D room geometry, first-person camera, lighting, fog, and 3D studio props.
- Studio work bays, desks, shelves, posters, pipes, projector, ink puddles, and a Bendy cutout.
- Find three notes, activate the pressure valve, and open the studio exit.
- Ink Demon pursuit and health.
- Henry / original-character switching (`Q`).
- Keyboard, mouse-look, and on-screen touch controls; drag the screen to look on touch devices.
- Local browser saves with LocalStorage. No Puter, account, or cloud-save dependency.

## Controls

- `WASD`: move
- Mouse: look around (click the game to lock the pointer)
- `E`: interact / read notes
- `Shift`: run
- `Q`: switch character
- `Esc`: pause

## Performance

The scene is intentionally low-poly and uses lightweight lighting without real-time shadow maps, to keep the browser build more manageable on Chromebooks.
