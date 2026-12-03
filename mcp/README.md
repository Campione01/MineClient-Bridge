# MineClient Bridge MCP

This directory contains a dependency-free stdio MCP server for MineClient Bridge.

The stdio transport is UTF-8 newline-delimited JSON (NDJSON), not Content-Length
framing. Each incoming line is limited to 1 MiB before its LF terminator, including
when the line is still incomplete. Stdout contains only JSON-RPC messages.

## Requirements

- Node.js 20 or newer.
- MineClient Bridge installed in the target Minecraft client.
- Windows for `minecraft_client_launch`, because the prepared launcher uses a native background Desktop.

The other tools operate only on an explicitly registered, authenticated loopback bridge session. The current path contract uses normalized local Windows paths.

## Codex Configuration

```toml
[mcp_servers.mineclient_bridge]
command = '<absolute-path-to-node.exe>'
args = ['<absolute-path-to-repository>\mcp\mineclient-bridge-mcp.mjs']
startup_timeout_sec = 120

[mcp_servers.mineclient_bridge.env]
MINECLIENT_BRIDGE_PREPARED_ROOT_PARENTS = '<absolute-parent-for-prepared-runs>;<another-absolute-parent>'
MINECLIENT_BRIDGE_PREPARED_ROOT_PARENT = '<absolute-parent-for-prepared-runs>'
MINECLIENT_BRIDGE_STATE_DIR = '<private-absolute-session-state-directory>'
MINECLIENT_BRIDGE_POWERSHELL = '<absolute-path-to-pwsh.exe-or-powershell.exe>'
```

Restart Codex after changing MCP configuration.

### Prepared-root parents

`minecraft_client_launch` accepts a prepared root only when it lies strictly below a configured prepared-root parent. Set either variable or both:

- `MINECLIENT_BRIDGE_PREPARED_ROOT_PARENTS` lists up to eight parents separated by `;`, for example `F:\client-roots;E:\client-roots`.
- `MINECLIENT_BRIDGE_PREPARED_ROOT_PARENT` names one parent. When the list is also set, this parent joins it, and a parent named in both is used once. On its own it behaves as in 1.1.8.
- With neither set, the parent is `mineclient-bridge-runs` in the user's temporary directory.

Each parent in the list, and the single parent when the list is also set, must be a normalized absolute path that starts with a drive letter, so UNC and device paths are refused. The server does not start when the list has an empty entry, names a parent twice (ignoring case), contains parents nested in one another, or configures more than eight parents in total.

A launch uses the one parent that the prepared root lies below and applies the same checks to it as before: the parent must be an existing normal directory, the real path of the root must stay below the parent, and no reparse point may appear between the parent and the root or anywhere inside the root. Only that parent has to exist, so a configured parent on a missing folder or drive does not stop roots under the others. A root below none of the parents is refused, and the message lists the configured parents.

PowerShell 7 (`pwsh.exe`) is recommended when a prepared launcher references non-ASCII paths. Windows PowerShell 5.1 remains usable for ASCII-only launch inputs.

## Tools

- `minecraft_client_launch`
- `minecraft_client_register`
- `minecraft_client_status`
- `minecraft_client_frame`
- `minecraft_client_query`
- `minecraft_client_input`
- `minecraft_client_close`

Every tool declares a plain object input schema with no top-level `oneOf`, `anyOf` or `allOf`, so MCP clients that validate `tools/list` strictly load all seven tools. `minecraft_client_query` and `minecraft_client_input` select their operation with `kind`, and the server rejects any field that does not belong to that kind.

`minecraft_client_input` accepts these input kinds: `key`, `raw_key`, `look`, `mouse`, `text`, `command`, and `release_all`. Use `raw_key` with a Minecraft key name or short alias such as `key.keyboard.enter`, `escape`, or `f1`. Repeated raw-key presses and releases are idempotent. A tap completes an existing press or sends a new press/release pair, always ends released, and repeated taps remain independent. Named `key` taps drive the mapping's own bound key through that device's handler, so mods that read their controls from `InputEvent.Key` or `InputEvent.MouseButton` respond and every mapping sharing that key reacts; pass `exact: true` to target only the requested mapping, which is also how an unbound mapping is driven. Key, raw-key and world-mouse replies carry `mod_input_event`, which records whether a mod cancelled the input. `mouse` supports world button actions and coordinate-free world scroll as well as GUI coordinates. Session cleanup releases every tracked raw key. Use `command` with up to 256 command characters with or without a leading slash. All paths use the authenticated in-client bridge and do not inject operating-system input.

Launch roots are one-shot and must contain `final-preflight.json`, `launch.ps1`, and `launch/java-arguments.txt`. The launcher must preserve the MCP-provided `MINECLIENT_BRIDGE_*` environment variables when it starts Java. Every session is revalidated against its run ID, process ID, desktop, runtime root, evidence root, and authenticated bridge status.

Before launch, the server reads the ZIP directory of every JAR in the prepared `mods` folder, including ZIP64 archives with more than 65,535 entries, and requires exactly one MineClient Bridge JAR with the input isolation classes. A JAR whose directory cannot be read safely, such as a multi-disk archive, stops the launch.

Production descriptors are stored outside the repository. They contain the session token and must remain in a private user-owned directory. The MCP never returns or logs the token.

## Test

```powershell
npm test
```

The self-test covers all seven tools, launch and registration identity, PNG transport, bounded queries and inputs including commands and raw keys, release-before-close behavior, exact PID exit, and secret redaction. It also checks the JAR directory reader against ordinary, ZIP64 and malformed archives; `node self-test.mjs --zip64-directory-only` runs just those cases. The prepared-root parent cases cover launching under a second parent, refusals outside every parent, a missing parent, merging the two variables and every refused configuration; `node self-test.mjs --prepared-root-parents-only` runs just those cases.

The transport gate also covers initialize/tools/list over real stdio, clean output,
fragmented UTF-8, coalesced requests, CRLF, malformed JSON and complete/incomplete
line-size limits. Do not deploy the MCP adapter before this full test command
passes. After deployment, run the same tests from the installed directory and
verify that its server SHA-256 matches the tested source.
