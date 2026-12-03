# 1.1.9

This release changes only the MCP adapter. The NeoForge mod is unchanged and
stays at 1.1.8: there is no 1.1.9 Bridge JAR, and clients keep the 1.1.8 JAR.

## Several prepared-root parents

`minecraft_client_launch` accepted prepared roots below exactly one parent
folder, so a root kept on another drive could not be launched.

- The new `MINECLIENT_BRIDGE_PREPARED_ROOT_PARENTS` lists up to eight parents
  separated by `;`, for example `F:\client-roots;E:\client-roots`. Each entry
  must be a normalized absolute path that starts with a drive letter; UNC and
  device paths are refused.
- `MINECLIENT_BRIDGE_PREPARED_ROOT_PARENT` keeps working. Set on its own, it
  accepts and refuses exactly the roots that 1.1.8 did. When the list is also
  set, its parent joins the list, and a parent named in both is used once.
  With neither variable set, the parent is still `mineclient-bridge-runs` in
  the user's temporary directory.
- The server does not start when the list has an empty entry, names a parent
  twice (ignoring case) or contains parents nested in one another, or when
  the two variables together configure more than eight parents.
- A launch picks the one parent that the prepared root lies below and runs
  every existing check against it: the parent must be an existing normal
  directory, the real path of the root must stay below it, and no reparse
  point may appear between the parent and the root or inside the root. Only
  that parent has to exist, so a parent on a missing folder or drive does not
  stop roots under the others.
- A root below none of the parents is refused, and the message lists the
  configured parents. With a single parent the message is the 1.1.8 one.
- The `prepared_root` description of `minecraft_client_launch` refers to the
  configured prepared-root parents instead of a fixed folder.
- The server reports version 1.1.9.

## Upgrade notes

- Only the MCP adapter changes. Replace the adapter files and keep the 1.1.8
  Bridge JAR in the client's `mods` folder.
- A configuration that sets only `MINECLIENT_BRIDGE_PREPARED_ROOT_PARENT`
  needs no change.
