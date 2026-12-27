# 1.1.10

This release changes only the MCP adapter. The NeoForge mod is unchanged and
stays at 1.1.8: there is no 1.1.10 Bridge JAR, and clients keep the 1.1.8 JAR.

## Held keys survive the exit of another adapter

When an adapter exited, it released all input in every session registered in
its state directory. With several adapters sharing one directory, each exit let
go of keys that another adapter was still holding, so a held movement key could
stop halfway through a run.

- On exit an adapter now releases input only in the sessions it sent input to.
  Reading status, frames or queries does not count as input.
- `release_all` and `minecraft_client_close` work as before.
- If two adapters send input to the same session, the exit of either one still
  releases everything held in that session.
- If an adapter is killed before it can clean up, its held input stays until
  `release_all`, the close of that client or the client's own exit. The exit of
  an unrelated adapter no longer clears it.
- The server reports version 1.1.10.

## Upgrade notes

- Only the MCP adapter changes. Replace the adapter files and keep the 1.1.8
  Bridge JAR in the client's `mods` folder.
- An adapter that is already running keeps the old behavior until it is
  restarted.
