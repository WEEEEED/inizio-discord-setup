# read-all

Our build of Sunbird's `read-all` (sunbird 0.8.1, `plugins/read-all`, EUPL-1.2, by acasamit and toxin.zero),
shipped inside the launcher. The official builds need a newer engine than the one the launcher keeps, so
this one takes their place.

Change from upstream 1.1.0: the button also reads servers whose only mentions are in a muted server or in
a voice channel's chat. Upstream looked at the unread channels alone, which leave those out, and said "No
unread servers" while the badge stayed.

## Build

1. Get the Sunbird 0.8.1 source and put this folder in its `plugins/` in place of the one there.
2. Install `plugin-pack` from the Sunbird 0.8.4 source, and binaryen `version_133` (`wasm-opt` on PATH).
3. In `plugins/`: `plugin-pack read-all --out dist`.
