# inizio-message-logger

Our build of Sunbird's `message-logger` (sunbird-tools/plugins, EUPL-1.2, by amaanq), shipped inside
Inizio Discord as `inizio-message-logger.wasm`. It has its own name so Sunbird's catalog updates
don't replace it.

Changes from upstream 0.4.16:

- Bot messages are logged too: `ignoreBots` defaults to off.
- "Clear Message Logs" is in the right-click menu on every person (bots too), channel, server and
  message, whenever anything is kept. It clears at once, with no dialog, and shows a short toast.
- Cleared rows stay red until they leave, instead of turning into plain messages first, and they
  leave at once: Phoenix runs queued deletes before its next gateway event, so the plugin marks the
  open chat read (`POST .../ack`), which brings a `MESSAGE_ACK` right away.
- Delete pressed on a red row (Discord still draws the button on your own messages) takes it off the
  screen: Discord answers 404, and the row leaves like a cleared one.

## Build

1. Clone `https://github.com/sunbird-tools/plugins` at the commit in `UPSTREAM`, copy this folder in,
   and add `"inizio-message-logger"` to the workspace `members`.
2. Install `plugin-pack` from the SDK commit the workspace pins, and binaryen `version_133` (`wasm-opt`
   on PATH):
   `cargo install --locked --git https://github.com/sunbird-tools/sunbird --rev <rev> plugin-pack`
3. `plugin-pack inizio-message-logger --out dist` builds `dist/inizio-message-logger.wasm`.
