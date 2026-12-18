# Commands Reference

All OakPerms commands live under **`/perms`** (alias: **`/oakperms`**) and require the **`oakperms:admin`** permission (OP level 4 by default).

> [!TIP]
> **Quoting rule:** Because Minecraft's Brigadier parser treats `:` and `*` as special characters, wrap permission nodes containing them in double quotes:
> `/perms group set staff "*" true`
> `/perms group set settler "myplugin:waystones.place" true`

> [!TIP]
> **Dynamic Tab-completion:** Press `Tab` on `<group>`, `<parent>`, `<track>`, or `<key>` to autocomplete live values with layer and weight tooltips.

---

## General & Governance Commands

| Command | Description |
| --- | --- |
| `/perms reload` | Validates and hot-reloads `config.toml`, `groups.toml`, and `tracks.toml`. |
| `/perms check <player> <node>` | Evaluates a node for `<player>` and displays `ALLOW`, `DENY`, or `UNSET` along with the exact source rule. |
| `/perms diff <groupA> <groupB>` | Compares effective permissions (including inherited) and metadata between two groups. |
| `/perms audit` | Scans for redundant inherited permissions, non-staff `*` wildcards, missing parents, cycles, and unobserved nodes. |
| `/perms verbose <on\|off>` | Toggles live permission check tracing in your chat (or server console). |

---

## Group Management

| Command | Description |
| --- | --- |
| `/perms group list` | Lists all groups sorted by weight with their layer and parent count. |
| `/perms group create <name>` | Creates a new group (defaults to `progression` layer, weight `0`). |
| `/perms group delete <name>` | Deletes a group (the configured `default` group cannot be deleted). |
| `/perms group info <name>` | Displays a group's layer, weight, parents, permissions, and metadata. |
| `/perms group weight <name> <weight>` | Sets a group's numeric priority weight (higher wins). |
| `/perms group layer <name> <progression\|utility\|staff>` | Assigns the group's architectural layer. |
| `/perms group set <name> <node> <true\|false>` | Grants (`true`) or explicitly negates (`false`) a permission node. |
| `/perms group unset <name> <node>` | Removes a permission node from the group. |
| `/perms group parent add <name> <parent>` | Adds a parent group for inheritance. |
| `/perms group parent remove <name> <parent>` | Removes a parent group. |
| `/perms group meta set <name> <key> <value>` | Sets metadata (`badge`, `badge_font`, `color`, `prefix`, `suffix`, `display_name`). Spaces and `#hex` values work without quotes. |

---

## User Management

| Command | Description |
| --- | --- |
| `/perms user <player> info` | Shows a player's active groups, primary group, effective metadata, and direct nodes. |
| `/perms user <player> parent add <group> [duration]` | Adds a player to a group permanently or temporarily (e.g., `7d`, `2h`, `30m`). |
| `/perms user <player> parent remove <group>` | Removes a player from a group. |
| `/perms user <player> set <node> <true\|false> [duration]` | Sets a direct permission node on a player (optional expiry duration). |
| `/perms user <player> unset <node>` | Removes a direct permission node from a player. |
| `/perms user <player> meta set <key> <value>` | Sets direct metadata on a player (overrides group metadata). |
| `/perms user <player> promote <track>` | Promotes a player one step up `<track>`. |
| `/perms user <player> demote <track>` | Demotes a player one step down `<track>`. |

---

## Common Examples

```text
# Grant a 7-day supporter role
/perms user Alex parent add supporter 7d

# Explicitly block a command on the default group
/perms group set default "myplugin:command.tpa" false

# Set a custom hex color and badge for a rank
/perms group meta set warden color #5486DB
/perms group meta set warden badge Warden

# Compare two ranks before promoting players
/perms diff settler warden
```
