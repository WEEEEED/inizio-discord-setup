# inizio-reviewdb

Our build of Sunbird's `reviewdb` (sunbird-tools/plugins, EUPL-1.2, by mantikafasi), shipped inside
Inizio Discord as `inizio-reviewdb.wasm`. It has its own name so Sunbird's catalog updates
don't replace it, and so it keeps working now that upstream left Sunbird's plugin index.

Changes from upstream 0.2.5:

- "Reviews" is also in the right-click menu on a person (member list, DM list, a message's author,
  voice channel), not only on a message. Both open the same page.
- Closing the page and pressing Reviews again on the same person opens it again. Upstream kept the
  closed page and showed nothing on the second press.

## Build

1. Clone `https://github.com/sunbird-tools/plugins` at the commit in `UPSTREAM`, copy this folder in,
   and add `"inizio-reviewdb"` to the workspace `members`.
2. Install `plugin-pack` from the SDK commit the workspace pins, and binaryen `version_133` (`wasm-opt`
   on PATH):
   `cargo install --locked --git https://github.com/sunbird-tools/sunbird --rev <rev> plugin-pack`
3. `plugin-pack inizio-reviewdb --out dist` builds `dist/inizio-reviewdb.wasm`.
