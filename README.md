# Hungry Horace

A mobile-friendly HTML5 clone of the classic 1982 arcade game **Hungry Horace**, built as a single zero-dependency page ready for GitHub Pages.

## Play Online

**[Play Hungry Horace on GitHub Pages](https://kevinrose42.github.io/hungry-horace/)**

Open the link on your phone to play immediately — swipe on the maze or tap the on-screen D-pad.

## Features

- **4 Looping Park Mazes**: *Sunny Meadow*, *Rose Garden*, *Hedge Labyrinth*, and *Twilight Park* with wrap-around side tunnels and escalating guard speeds.
- **Alarm Bell Panic Mode**: Collect a golden bell to panic the park guards for 7.5 seconds and chomp them for escalating bonus points (`200`, `400`, `600`, `800`).
- **Bonus Picnic Items**: Cherries, apples, and sandwiches periodically spawn in the center for `100 × park` points.
- **Phone-First Controls**:
  - On-screen touch D-pad with visual press feedback and haptic vibration
  - Direct swipe gestures on the game canvas
  - Direction buffering for crisp corner turning
  - Keyboard support (`Arrow` keys / `WASD`, `P` to pause, `Space`/`Enter` to start)
- **Synthesized Chiptune SFX**: Pure Web Audio API arcade sound effects with a mute toggle.
- **High Score Persistence**: Saved locally in `localStorage`.
- **Light & Dark Mode**: Adapts automatically to your device theme with zero external dependencies.

## Local Development

Simply open `index.html` in any modern browser.
