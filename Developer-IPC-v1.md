# Developer Guide: Open IPC v1

OakPerms exposes a versioned JSON **IPC v1** contract over Pumpkin's native plugin IPC channel (`"oakperms"`), so any Wasm plugin can read ranks, badges, colors, metadata, and permissions without extra bridge dependencies.

---

## Envelope Format

All requests and responses use a versioned JSON envelope:

```json
{
  "version": 1,
  "payload": { ... }
}
```

Send requests using `pumpkin_plugin_api::ipc::send_ipc_message("oakperms", bytes)` and listen for replies on your plugin's IPC handler.

---

## Read Operations (Open to All Plugins)

### `ping`
Health check to verify OakPerms is installed and responsive.

```json
// Request payload
{ "op": "ping" }

// Response payload
{ "status": "pong", "plugin": "oakperms", "plugin_version": "0.2.0" }
```

### `get_user_summary`
Returns a player's resolved primary group, all active groups, highest weight, and common metadata (`prefix`, `suffix`, `color`, `badge`, `badge_font`, plus the full `meta` map). Ideal for chat formatting, tab lists, and nameplates.

```json
// Request payload
{
  "op": "get_user_summary",
  "player_uuid": "0123456789abcdef0123456789abcdef",
  "world": "minecraft:overworld"
}

// Response payload
{
  "status": "user_summary",
  "player_uuid": "0123456789abcdef0123456789abcdef",
  "primary_group": "settler",
  "groups": ["settler", "default"],
  "weight": 10,
  "prefix": null,
  "suffix": null,
  "color": "#7FB36A",
  "badge": "Settler",
  "badge_font": null,
  "meta": {
    "badge": "Settler",
    "color": "#7FB36A",
    "display_name": "Settler"
  }
}
```

### `get_meta`
Fetches a single metadata key for a player.

```json
// Request payload
{
  "op": "get_meta",
  "player_uuid": "0123456789abcdef0123456789abcdef",
  "key": "badge",
  "world": null
}

// Response payload
{
  "status": "meta_value",
  "player_uuid": "0123456789abcdef0123456789abcdef",
  "key": "badge",
  "value": "Settler"
}
```

### `has_permission`
Evaluates a permission node directly via OakPerms' resolver.

```json
// Request payload
{
  "op": "has_permission",
  "player_uuid": "0123456789abcdef0123456789abcdef",
  "permission": "myplugin:feature.use",
  "world": "minecraft:overworld"
}

// Response payload
{
  "status": "permission_result",
  "player_uuid": "0123456789abcdef0123456789abcdef",
  "permission": "myplugin:feature.use",
  "allowed": true
}
```

---

## Write Operations (Allowlisted Plugins Only)

Write operations require the calling plugin's ID to be listed in `config.toml`:

```toml
ipc_write_allowlist = ["my-rpg-plugin"]
```

Supported write payloads:

- `add_group`: `{ "op": "add_group", "player_uuid": "...", "group": "settler", "duration": "7d" }` (`duration` optional)
- `remove_group`: `{ "op": "remove_group", "player_uuid": "...", "group": "settler" }`
- `promote`: `{ "op": "promote", "player_uuid": "...", "track": "progression" }`
- `demote`: `{ "op": "demote", "player_uuid": "...", "track": "progression" }`

Write replies return `{ "status": "ok", "message": "..." }` or `{ "status": "error", "message": "..." }`.

---

## Minimal Rust Example

```rust
use serde_json::json;

let req = json!({
    "version": 1,
    "payload": {
        "op": "get_user_summary",
        "player_uuid": player_uuid_hex,
        "world": "minecraft:overworld"
    }
});

let bytes = serde_json::to_vec(&req)?;
pumpkin_plugin_api::ipc::send_ipc_message("oakperms", &bytes);
```

Full Rust types are available in [`crates/oakperms-core/src/ipc.rs`](https://github.com/okereke-dev/oakperms/blob/main/crates/oakperms-core/src/ipc.rs).
