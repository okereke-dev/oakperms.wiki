<div align="center">
  <img src="https://raw.githubusercontent.com/okereke-dev/oakperms/main/assets/logo.jpg" alt="OakPerms Logo" width="120" />
  <h1>Welcome to the OakPerms Wiki</h1>
  <p><strong>Layered permissions, rank tracks, and governance tooling for Pumpkin (Minecraft in Rust).</strong></p>
</div>

---

**OakPerms** is a zero-patch WebAssembly (`wasm32-wasip3`) permissions plugin for **Pumpkin** servers. Instead of piling every permission into one flat list, OakPerms organizes groups into clean **layers** (`progression`, `utility`, and `staff`) with cycle-safe weighted inheritance, dual contexts (`world` + `gamemode`), temporary expirations, and built-in audit tooling.

## Where Should I Start?

| If you want to… | Go to… |
| --- | --- |
| Install OakPerms and set up your first admin rank in 3 minutes | **[Installation & Quick Start](Installation-and-Quick-Start)** |
| Design clean RPG / SMP ranks without conflicting prefixes or weights | **[Layered Architecture Guide](Layered-Architecture-Guide)** |
| Look up any `/perms` command and quoting rules | **[Commands Reference](Commands-Reference)** |
| Edit `config.toml`, `groups.toml`, `tracks.toml`, or contexts by hand | **[Configuration & Data Files](Configuration-and-Data-Files)** |
| Compare ranks, catch redundant nodes, or debug live checks | **[Governance: Diff, Audit & Verbose](Governance-Diff-Audit-Verbose)** |
| Query ranks, badges, colors, or permissions from another Pumpkin plugin | **[Developer Guide: Open IPC v1](Developer-IPC-v1)** |

## Key Concepts at a Glance

- **Zero server patches:** runs on stock Pumpkin `0.3.0+26.4-26.70` via `PlayerPermissionCheckEvent`.
- **Safe reloads:** `/perms reload` validates your TOML files completely before swapping live state—a typo never breaks your running server.
- **Dynamic Tab-completion:** press `Tab` on any group, track, or metadata key to see live suggestions with layer and weight tooltips.
- **Human-readable files:** groups and tracks live in clean TOML; player assignments are stored atomically in JSON.
