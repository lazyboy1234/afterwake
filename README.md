# Afterwake: The Hollow Crown

A single-file 3D browser boss-fight arena powered by **Three.js**, **Rapier3D** physics, and an online-learning boss AI (`Veyr`) that adapts to your dodging habits, attack timing, and party composition across hunts.

**Play Live:** [https://lazyboy1234.github.io/afterwake/](https://lazyboy1234.github.io/afterwake/)

## Technical Architecture

Everything runs client-side directly in the browser from a self-contained bundle (`index.html`), with no backend required:

- **Adaptive Boss AI (`Crown` + `Watcher`):**
  - **Contextual Bandit Attack & Feint Selection (`Crown`):** Evaluates 10 attack and feint arms (`claw`, `sweep`, `breath`, `leap`, plus 6 feint-to-real combinations) with a linear Thompson-sampling style policy over combat state features, tracking reward per trick and kill-priority order across party roles.
  - **Online Dodge-Prediction (`Watcher`):** Maintains a per-fighter 14-feature Recursive Least Squares (RLS) aim model that predicts how each character moves when Veyr aims straight, left, or right, shifting weights after every hit or miss.
  - **Persistent Memory:** Boss weights, hunt counts, and learned habits persist across matches in `localStorage` (with a built-in reset and inspectable memory ledger).
- **Neural Teammate Predictors (`Seer`):**
  - Each AI party role runs an embedded 8-bit quantized 2-hidden-layer MLP (`64 -> 48`) over a 12-frame (`1.2 s`) sliding observation window (26 frame features + 22 context features = 334 inputs) to forecast Veyr's next move, target, and impact ETA.
- **3D Rendering & Physics:**
  - Real-time Three.js WebGL arena with procedural materials, audio synthesis, and dynamic combat VFX.
  - Fixed-timestep (`60 Hz`) Rapier3D physics world (`Bodies`) simulating fighter collisions, moving claw/tail hitboxes, destructible arena debris, and articulated ragdolls on knockdown.

## Game Modes & Party Roster

- **Solo Duel:** Fight Veyr as **Rook** with a sword, stamina bar, and three healing flasks, or run automated 10-round training sprints and watch replays from the boss's memory ledger.
- **Party Trials & Five-Fighter Raid:** Build a custom squad from five archetypes (**Oren** Warden, **Vale** Sentinel, **Rook** Swordsman, **Lark** Archer, **Iria** Cleric), customize abilities and starting formations, and progress through adaptive boss tiers.

## Controls

| Action | Keyboard | Mobile / Touch |
| :--- | :--- | :--- |
| Move | `W` `A` `S` `D` or Arrow keys | On-screen joystick |
| Basic Attack | `J` | Attack button |
| Class Skill / Spell | `E` | Skill button |
| Dash / Roll | `Space` | Dash button |
| Healing Flask (Solo) | `Q` | Flask button |
| Mute / Pause | `M` / `Esc` | Top-right HUD buttons |

## Local Development

Serve the repository root with any static HTTP server:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000/`.

## License

MIT License. See [LICENSE](LICENSE).
