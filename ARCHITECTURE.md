# Architecture — G0280: Farm Manager

## Audio & Simulation Systems

- **`FarmAudio`:** Procedural Web Audio synthesizer with `playPlant`, `playWater`, `playRefill`, `playHarvest`, `playHoe`, `playShoo`, `playSeasonChange`, `playWin`, and `playLose`.
- **Two-Season Clock:** Transitions from `SPRING` to `SUMMER` at `currentLevel.seasonDuration`, adjusting background palette, evaporation rates (`evapSpring` vs `evapSummer`), and crop affinity multipliers.
- **Moisture & Wilt:** Each plot tracks `moisture` (`0..1`), `growth` (`0..100`), and `wilt` (`0..1`); dry soil (`moisture <= 0.08`) pauses growth and accumulates wilt until withered at `1.0`.

## Rendering & HUD Pipeline

- **Dynamic Arena Layout (`computeArenaLayout`):** Computes responsive cell sizes (`cellW`, `cellH`) centered between the left `Stone Well` and right `Shipping Crate`.
- **2D World Renderer (`draw`):** Layers seasonal meadow gradient, pasture fence, guidance banner, mud puddles, well/crate, soil plots (moisture shading, furrows, crop growth stages, ripe sparkle halo), gopher mounds, farmer sprite, flying crows, raindrops, particles, and floating text.
- **Live HUD (`updateHUD`):** Updates the dual-season progress bar, harvest/gold quota indicators, and watering can charges.
