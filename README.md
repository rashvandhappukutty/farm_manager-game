# G0280: Farm Manager

A single-screen 2D HTML5 Canvas two-season farming and hazard management simulation. Cultivate, water, and harvest crops across Spring and Summer while defending your fields from crows, spreading weeds, heatwaves, flash storms, and burrowing gophers.

## Running the Game

Open `g0280_farm_manager.html` directly in any modern browser.

## Controls & Tool Hotbar

- **Smart Click-to-Walk:** Click any soil plot to walk there and perform the contextual action (clear weeds, harvest ripe crop, water dry crop, or plant selected seed), click the Stone Well to refill, or click crows/gophers to shoo/bonk them
- **Keyboard Movement:** `W/A/S/D` or `Arrow Keys` (`Space` acts on nearest plot or well)
- **Tools (`1`–`6`):** `1` Hoe / Clear, `2` Turnip, `3` Sweet Corn, `4` Sunflower, `5` Water Can, `6` Scarecrow
- **Utility Keys:** `P` Pause / Resume, `R` Restart stage

## Seasonal Crops

Planting or harvesting in a crop's ideal season grants **2× Gold** and **1.25× growth speed**.

| Crop | Ideal Season | Grow Time | Water Drain/s | Base Gold |
|---|---|---|---|---|
| Turnip | Spring | 10.5s | 0.055 | 45 G |
| Sweet Corn | Summer | 13.0s | 0.070 | 65 G |
| Sunflower | Summer | 15.5s | 0.090 | 95 G |

## Hazards & Field Defense

- **Hungry Crows:** Fly in and peck crop growth; shoo by clicking them or walking within `46px` (`+15G`)
- **Scarecrows (Tool 6):** Guard a **3×3 plot radius** against crows, weeds, and gophers; reclaim with the Hoe tool
- **Spreading Weeds:** Halt crop growth and spread orthogonally unless cleared with Hoe/click
- **Burrowing Gophers (Stages 4–5):** Emerge for `4.5s` before destroying a crop; click/walk to bonk (`+20G`)
- **Flash Rainstorms (Stages 4–5):** Automatically water all plots for `5.5s` but spawn slowing mud puddles and weeds
- **Stone Well Reserves (Stages 3–5):** Limited well capacity that regenerates continuously

## Stages & Targets

| Stage | Name | Grid | Season Length | Crop Target | Gold Target |
|---|---|---|---|---|---|
| 1 | Sunny Valley | 4×3 | 42s × 2 | 8 | 360 G |
| 2 | Crow & Blight Meadow | 4×3 | 45s × 2 | 11 | 560 G |
| 3 | Heatwave Ridge | 5×3 | 46s × 2 | 13 | 780 G |
| 4 | Storm & Gopher Hollow | 5×3 | 48s × 2 | 15 | 950 G |
| 5 | Grand Harvest Mastery | 5×4 | 50s × 2 | 20 | 1350 G |
