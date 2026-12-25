# game-activity-toggle

Our build of Sunbird's `game-activity-toggle` (sunbird 0.8.1, `plugins/game-activity-toggle`, EUPL-1.2, by
yeongaori), shipped inside the launcher as `plugins/old/game-activity-toggle.wasm`. The official builds need a
newer engine than the one the launcher keeps, and the last one that runs here (1.1.0) only shows the setting:
pressed, it says where to change it. So this one takes its place, on every PC that has it (`src/compat.rs`).

Change from upstream 1.0.0, which this starts from: the button shows the new state at once, presses in quick
succession end on the last one, and the state is read again from Discord after every change.

## Build

1. Get the Sunbird 0.8.1 source and put this folder in its `plugins/` in place of the one there.
2. Install `plugin-pack` from the Sunbird 0.8.4 source, and binaryen `version_133` (`wasm-opt` on PATH).
3. In `plugins/`: `plugin-pack game-activity-toggle --out dist`, then copy `dist/game-activity-toggle.wasm` to
   `plugins/old/` here.
