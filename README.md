# Super Mario: Pixel Adventure

A complete, dependency-free Mario-style platformer that runs in the browser. Every sprite, background, sound effect, and music note is generated in code — no image or audio files needed.

## Play

Open `index.html` in any modern browser. That's it.

## Controls

| Action | Keyboard | Touch |
| --- | --- | --- |
| Move | `←` `→` or `A` `D` | ◀ ▶ buttons |
| Jump | `Space`, `W`, or `↑` | A button |
| Run | `Shift` | B button |
| Pause | `P` or `Esc` | II button (touch devices) |
| Mute | `M` | ♪ button |

## Features

- 3 complete courses with different themes: Green Hills, Pipe Canyon, and Lava Keep
- Momentum-based running, variable-height jumps, coyote time, and jump buffering
- Goombas, stomp bounces, coins, question blocks, breakable bricks, pipes, and lava
- Mushroom power-ups that make Mario grow and survive an extra hit
- Checkpoints, lives, timer, score, 1-ups, and a saved local high score
- Title, pause, game-over, course-clear, and victory screens
- Chiptune music and sound effects generated with the Web Audio API
- Responsive 16:9 canvas with on-screen touch controls
- All art rendered procedurally on HTML5 Canvas

## Files

- `index.html` — page structure, HUD, menus, and touch controls
- `style.css` — arcade presentation, menus, responsive layout, CRT-style finish
- `game.js` — engine, physics, level data, rendering, audio, and controls

This is a fan-made tribute project; no Nintendo assets are included.

---

# Ritual: Daily Routine Tracker

A calm, dependency-free daily routine tracker, separate from the game above.

## Use

Open `routine-tracker.html` in any modern browser. No build step or install needed; data stays in this browser's LocalStorage.

## Highlights

- Time-block routines (Morning, Afternoon, Evening, plus custom blocks) with add, edit, delete, reorder, and drag-and-drop
- Daily progress ring, current and best streaks at an 80% goal, and a last-7-days chart with per-day detail
- Gentle reminders through in-app toasts and browser notifications (per-routine toggle, daily de-duplication)
- Automatic rollover at midnight that keeps every past day's log
- JSON export and import, starter routines on first run, and automatic light/dark theme

## Files

- `routine-tracker.html` — page structure, icon sprite, and dialogs
- `routine-style.css` — warm cream/forest theme, responsive layout, dark mode
- `routine-app.js` — state, storage, rendering, reminders, and analytics
