# Governance: Diff, Audit & Verbose

OakPerms ships with three built-in operational tools so you can verify permissions **before** opening a rank to players and keep your config clean over time.

---

## 1. Side-by-Side Group Comparison (`/perms diff`)

Before rolling out a new rank, compare its full effective permissions (including everything inherited from parents) against another group:

```text
/perms diff settler warden
```

Output shows:
- **Only in `settler`** — permissions present in the first group but not the second
- **Only in `warden`** — permissions added in the second group
- **Changed values** — nodes that flipped between `true` and `false`
- **Metadata differences** — changed `badge`, `color`, `prefix`, `suffix`, or `display_name`

---

## 2. Configuration Audit (`/perms audit`)

Run `/perms audit` after editing `groups.toml` or uninstalling plugins to catch silent issues early:

| Severity | Code | What It Catches |
| --- | --- | --- |
| `ERROR` | `missing_parent` | A group lists a parent that does not exist. |
| `ERROR` | `inheritance_cycle` | A circular parent loop (`A -> B -> A`). |
| `WARN` | `dangerous_wildcard` | A non-`staff` group grants `* = true`. |
| `WARN` | `redundant_permission` | A group declares the exact same permission value already inherited from a parent. |
| `INFO` | `unobserved_node` | A permission node configured on a group has never been checked since server startup (useful for spotting dead nodes from removed plugins). |

---

## 3. Live Check Tracing (`/perms verbose`)

When a player says *"I can't use this command"*—or when testing a new rank with a non-OP alt account—enable live tracing:

```text
/perms verbose on
```

Every permission check streams cleanly to your chat (or console) with:
- Player name
- Permission node checked
- Result (`ALLOW`, `DENY`, or `UNSET`)
- Exact deciding source (e.g., `group:settler`, `user:direct`, or `none`)

Disable it when finished:

```text
/perms verbose off
```

---

## Recommended Pre-Release Checklist

1. Edit `groups.toml` and run `/perms reload`.
2. Run `/perms audit` and resolve any `ERROR` or `WARN` items.
3. Run `/perms diff <previous_rank> <new_rank>` to confirm only intended perks changed.
4. Test with a non-OP account while `/perms verbose on` is active in console.
