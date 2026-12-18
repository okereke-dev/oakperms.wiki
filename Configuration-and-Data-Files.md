# Configuration & Data Files

All OakPerms files live in `plugins/data/oakperms/`. Files are written atomically (`<file>.tmp` + rename) to prevent corruption on unexpected shutdowns.

---

## `config.toml`

```toml
# Implicit fallback group inherited by every player.
default_group = "default"

# Logs every permission check to the server log when true.
# For interactive debugging, prefer `/perms verbose on`.
debug_checks = false

# Plugin IDs allowed to mutate groups/tracks via IPC v1.
# Empty by default (read-only IPC is open to all plugins).
ipc_write_allowlist = []
```

---

## `groups.toml`

Each group declares its `layer`, `weight`, `parents`, `permissions`, and `meta`.

```toml
[groups.default]
layer = "progression"
weight = 0
parents = []

[[groups.default.permissions]]
node = "rpg:command.profile"
value = true

[[groups.default.permissions]]
node = "rpg:command.tpa"
value = false

[groups.default.meta]
badge = "Wanderer"
color = "#89847F"
display_name = "Wanderer"

[groups.settler]
layer = "progression"
weight = 10
parents = ["default"]

# Context-scoped permission: only active in the Overworld while in Survival
[[groups.settler.permissions]]
node = "rpg:waystones.place"
value = true
world = "minecraft:overworld"
gamemode = "survival"

[groups.settler.meta]
badge = "Settler"
color = "#7FB36A"
display_name = "Settler"

[groups.staff]
layer = "staff"
weight = 1000
parents = ["default"]

[[groups.staff.permissions]]
node = "*"
value = true

[groups.staff.meta]
badge = "Staff"
color = "#F2C14E"
display_name = "Staff"
```

### Supported Wildcards & Negation

| Pattern | Matches | Priority |
| --- | --- | --- |
| `plugin:command.home` | Exact node only | Highest (`1000 + len`) |
| `plugin:command.*` | `plugin:command` and `plugin:command.<anything>` | Medium (`500 + prefix_len`) |
| `plugin:*` | Any node in the `plugin:` namespace | Lower (`200 + prefix_len`) |
| `*` | Every permission node | Lowest (`1`) |

Set `value = false` on any pattern to explicitly deny it.

### Context Fields (`world` & `gamemode`)

Both permission nodes and user group assignments support optional context filters:

- `world` — dimension identifier (case-insensitive), e.g. `"minecraft:overworld"`, `"minecraft:the_nether"`, `"minecraft:the_end"`
- `gamemode` — `"survival"`, `"creative"`, `"adventure"`, `"spectator"`

If omitted, the rule applies globally across all worlds and gamemodes.

---

## `tracks.toml`

Ordered lists of groups used by `/perms user <player> promote|demote <track>`:

```toml
[tracks.progression]
layer = "progression"
groups = ["default", "settler", "warden", "elder"]

[tracks.staff]
layer = "staff"
groups = ["helper", "moderator", "admin"]
```

---

## `users.json`

Managed automatically by OakPerms when players are assigned groups, direct permissions, or user metadata:

```json
{
  "users": {
    "0123456789abcdef0123456789abcdef": {
      "last_name": "Alex",
      "groups": [
        { "group": "settler" },
        { "group": "supporter", "expires_at_secs": 1800000000 }
      ],
      "permissions": [],
      "meta": {}
    }
  }
}
```

### Duration Syntax

Temporary permissions and group assignments accept human-friendly durations:

| Suffix | Unit | Example |
| --- | --- | --- |
| `s` | Seconds | `30s` |
| `m` | Minutes | `15m` |
| `h` | Hours | `12h` |
| `d` | Days | `7d` |
