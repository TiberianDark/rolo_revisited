# Rolo Revisited v1.1

**Windows x64**

Rolo Revisited v1.1 introduces a new Game Over screen, improves frame pacing with VSync enabled and fixes a first-launch issue that could prevent the game from opening after ROM extraction.

## New features

- The Game Over screen now features a pixel-art sunset and forest, your final score and the percentage of the 70 campaign jigsaw pieces you completed.
- Press **Enter** or **Start** to begin a new game, **F9** to load your saved world-map checkpoint or **Esc** to quit. If no valid checkpoint is available, the screen shows **No saved map**.
- The new application icon supports ten Windows icon sizes, from 16 × 16 to 256 × 256 pixels.
- You can check the version in the **F8 Options** menu or the executable’s Windows file properties.

## Performance improvements

- The game clock now smooths out uneven frame intervals with VSync enabled, reducing repeated frames and double updates while preserving the intended gameplay speed.
- Improved timing consistency across different monitor refresh rates and limited bursts of catch-up updates after long delays.
- Gameplay and rendering pause while the window is minimised, reducing CPU and GPU usage.
- The Options menu waits for input or window events before redrawing.

## Bug fixes

- Removed an extra blank line in the resource manifest that caused setup to reject a valid ROM extraction.
- Fixed a timing issue that could delay the first gameplay update after a level transition.
- Corrected the Level 1 completion check so it keeps the exit in view when moving the camera.
- Cleared the Game Over state when restarting or loading a saved map.
- Added a packaging check to catch mismatches between the resource manifest, setup script and game executable.

## Downloads

| File | Use |
| --- | --- |
| `Rolo-v1.1-Update.zip` | Update an existing Windows installation |
| `Rolo-v1.1-Windows.zip` | Install the complete Windows build |

## Installation

**Existing players** — Close the game and extract `Rolo-v1.1-Update.zip` into the folder containing `RoloGame.exe`. Replace the matching files when prompted. Keep your existing `resources-v1` folder to preserve saves and extracted resources.

**New players** — Extract `Rolo-v1.1-Windows.zip` into a writable folder. Launch `RoloGame.exe` and select your supported original ROM when prompted.

Neither archive includes a ROM or extracted game resources. You must supply your own supported ROM.
