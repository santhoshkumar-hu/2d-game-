# Abyssal Foundry

A single-file HTML5 canvas game about sorting deep-sea ore while managing turbine noise, reef tides, and patrolling sentries.

## Play

Open `index.html` in a modern browser. No build step, dependencies, or external assets are required.

## Controls

- **Up / Down arrows** or **mouse wheel** — raise or lower turbine RPM.
- **Spacebar** — purge clogs and vent ore back toward the center.
- **Start Shift / Next Shift / Retry Shift** — control the five-shift campaign.

Match ore to the collector pockets: amber for heavy ore, magenta for medium ore, and cyan for light ore. Keep RPM high enough to move ore, but below the sentries' sonar reach when possible. Calcifying gates, volatile isotopes, heavy nuggets, and the low-tide ebb add hazards as shifts advance.

## Implementation

All rendering, responsive canvas sizing, polar physics, collision handling, HUD, menus, progression, particle pooling, and synthesized Web Audio are contained in `index.html`. The game uses `requestAnimationFrame` and the browser's Canvas and Web Audio APIs.

The Git history records each of the 30 requested development phases as its own commit.
