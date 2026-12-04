# Architecture — G0280: Farm Manager

## Audio & Simulation Systems

- **`FarmAudio`:** Procedural Web Audio synthesizer with `playPlant`, `playWater`, `playRefill`, `playHarvest`, `playHoe`, `playShoo`, `playSeasonChange`, `playWin`, and `playLose`.
- **Two-Season Clock:** Transitions from `SPRING` to `SUMMER` at `currentLevel.seasonDuration`, adjusting background palette, evaporation rates (`evapSpring` vs `evapSummer`), and crop affinity multipliers.
- **Moisture & Wilt:** Each plot tracks `moisture` (`0..1`), `growth` (`0..100`), and `wilt` (`0..1`); dry soil (`moisture <= 0.08`) pauses growth and accumulates wilt until withered at `1.0`.
