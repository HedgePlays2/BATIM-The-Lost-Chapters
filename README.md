# Bendy and the Ink Machine: The Lost Chapters

A chapter-based BATIM fangame prototype blending classic cartoon horror with BATDR-style atmosphere. Explore the animation studio, uncover its secrets, and survive what the ink has become.

## Play

Enable GitHub Pages for this repository (Settings → Pages → Deploy from a branch → `main` / root).

The current Chapter 1 prototype uses a real-time **Three.js 3D scene** with a first-person camera. The 3D engine is loaded from jsDelivr, so an internet connection is required when playing.

## Current build

- Real 3D room geometry, first-person camera, lighting, fog, and studio props.
- Animation desks, shelves, posters, pipes, projector, Bendy cutout, ink puddles, and ceiling fixtures.
- Animated projector reels, subtle lamp flicker, and moving ink puddle surfaces.
- Restore power by activating three studio relays, turn the pressure valve, then start the Ink Machine and escape while the Ink Demon hunts you. Collectible notes provide extra story context.
- Ink Demon search / chase / attack behavior, animated limbs, health, and damage feedback; the creature awakens when the Ink Machine starts.
- Henry / original-character switching (`Q`).
- Keyboard, mouse-look, and on-screen touch controls; drag the screen to look on touch devices.
- Local browser saves with LocalStorage, including relay and machine progression. No Puter, account, or cloud-save dependency.

## Controls

- `WASD`: move
- Mouse: look around (click the game to lock the pointer)
- `E`: interact / read notes
- `Shift`: run
- `Q`: switch character
- `Esc`: pause

## Performance

The scene is intentionally low-poly and uses lightweight lighting without real-time shadow maps, to keep the browser build more manageable on Chromebooks.
