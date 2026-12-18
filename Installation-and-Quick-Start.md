# Installation & Quick Start

Get OakPerms running on your Pumpkin server in a few minutes.

## Requirements

- **Pumpkin:** `0.3.0+26.4-26.70` (or compatible `pumpkin-plugin-api`)
- **If building from source:** Rust toolchain with the `wasm32-wasip3` target (`rustup target add wasm32-wasip3`)

---

## 1. Install the Plugin

1. Build or download `oakperms.wasm`:
   ```bash
   git clone https://github.com/okereke-dev/oakperms.git
   cd oakperms
   make build
   ```
   The compiled plugin is output to:
   ```text
   target/wasm32-wasip3/release/oakperms.wasm
   ```
2. Copy `oakperms.wasm` into your Pumpkin server's `plugins/` folder.
3. Start your Pumpkin server.

> [!IMPORTANT]
> On first startup, grant the **`fs.write.data`** permission to `oakperms` so it can create and persist its configuration and user files under `plugins/data/oakperms/`.

When loaded successfully, you will see:
```text
OakPerms 0.2.1 loaded (layered groups, wildcards, world+gamemode contexts, diff, audit, verbose, IPC v1).
```

---

## 2. Generated Files

OakPerms automatically creates four files inside `plugins/data/oakperms/`:

- `config.toml` — global plugin settings
- `groups.toml` — starter `default` and `staff` groups
- `tracks.toml` — promotion/demotion tracks
- `users.json` — player assignments (created on first user change)

---

## 3. Assign Your First Admin Rank

From the **server console** (or as an OP level 4 player), add yourself to the built-in `staff` group:

```text
perms user <YourName> parent add staff
```

Verify your permissions immediately:

```text
perms user <YourName> info
perms check <YourName> "oakperms:admin"
```

---

## 4. Create Your First Progression Rank

```text
/perms group create settler
/perms group layer settler progression
/perms group weight settler 10
/perms group parent add settler default
/perms group meta set settler badge Settler
/perms group meta set settler color #8FD16A
/perms group set settler "myplugin:feature.use" true
```

Now test Tab-completion—type `/perms user <YourName> parent add ` and press `Tab` to see `settler` appear with its layer and weight tooltip.

---

## 5. Safe Editing & Reloading

You can edit `config.toml`, `groups.toml`, and `tracks.toml` directly in any text editor and apply them without restarting:

```text
/perms reload
```

If there is a TOML syntax error, OakPerms reports the exact error and **keeps your previous live permissions active**.

---

**Next:** Learn how to structure your ranks cleanly in the **[Layered Architecture Guide](Layered-Architecture-Guide)**.
