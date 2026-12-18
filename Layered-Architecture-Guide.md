# Layered Architecture Guide

The most common mistake on growing Minecraft servers is mixing gameplay progression, donor/cosmetic perks, and staff moderation into one flat rank list. OakPerms solves this with **three explicit group layers**.

```mermaid
flowchart TD
    subgraph Staff["Staff Layer (weight 800-1000)"]
        admin["admin (1000)"] --> mod["moderator (900)"]
        dev["developer (800)"]
    end

    subgraph Utility["Utility Layer (weight 0 or low)"]
        supporter["supporter (15)"]
        event["event_winner (0)"]
    end

    subgraph Progression["Progression Layer (weight 0-99)"]
        legend["rank_99_legend (99)"] --> mid["..."]
        mid --> wanderer["rank_01_wanderer (1)"]
        wanderer --> def["default (0)"]
    end

    mod --> def
    dev --> def
```

---

## The Three Layers

| Layer | Purpose | Typical Weights | Inheritance Rule |
| --- | --- | --- | --- |
| **`progression`** | Gameplay / RPG ranks players earn by playing (e.g., tiers 0–99) | `0` – `99` | **Strict single-parent chain** (`rank_02` → `rank_01` → `default`) |
| **`utility`** | Orthogonal roles: supporters, cosmetics, seasonal tags, Discord sync markers | `0` – `50` | **No inheritance** (standalone perks that never overwrite your progression rank) |
| **`staff`** | Moderation and administration (`helper` → `moderator` → `admin`) | `800` – `1000` | Separate chain inheriting `default`; high weight guarantees staff badges/perms win |

---

## Why Strict Inheritance Matters

Every group in a progression ladder should **only declare the new permissions it unlocks**, never copy-paste the previous rank's permissions.

- **Good:** `rank_02_drifter` inherits `rank_01_wanderer` and only adds its own new node or perk.
- **Bad:** duplicating `myplugin:command.profile` on every rank from 1 to 50.

If you ever accidentally duplicate an inherited node, run `/perms audit`—OakPerms detects and flags it automatically.

---

## How Weights & Metadata Resolution Work

When a player belongs to multiple groups (for example, `rank_40_ranger` in `progression` + `supporter` in `utility` + `moderator` in `staff`):

1. **Permissions** combine from all active groups. More specific nodes beat wildcards; direct user nodes beat group nodes; among equal specificity, the higher-weight group wins.
2. **Metadata** (`badge`, `color`, `prefix`, `suffix`, `display_name`) is resolved from the **highest-weight group** that defines that key.
   - If `supporter` has `weight = 0` and omits `badge`, a player's RPG rank badge stays visible while they still receive their supporter perks.
   - If a staff member has `moderator` (`weight = 900`), their `Moderator` badge cleanly takes priority over their progression rank.

---

## Using Tracks for Clean Promotions

Define ordered tracks in `tracks.toml`:

```toml
[tracks.progression]
layer = "progression"
groups = ["default", "settler", "warden", "elder"]

[tracks.staff]
layer = "staff"
groups = ["helper", "moderator", "admin"]
```

Then promote or demote players with a single command:

```text
/perms user Alex promote progression
/perms user Alex demote progression
```

OakPerms automatically swaps the player to the next/previous group in that track without touching their `utility` or `staff` groups.

---

**Next:** Browse every command in the **[Commands Reference](Commands-Reference)**.
