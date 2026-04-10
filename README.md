# ANS (Atomic Next-State)

## A minimalist Btrfs snapshot manager — now a proper Ops tool.

**ANS** is a lightweight shell script designed to manage read-only snapshots and rollbacks for Btrfs subvolumes. Starting with v0.0.3, it is no longer just a convenience script — it is a real debug/ops wrapper with process visibility, PID tracing, and structured execution logging.

---

### ⚙️ Configuration

The script assumes a specific directory structure under `/overlay`. Ensure your Btrfs filesystem is mounted and organized as follows:

- `/overlay/current` — The active, writable subvolume.
- `/overlay/snapshots` — The directory where read-only snapshots are stored (auto-created if missing).

> [!IMPORTANT]
> This script requires root privileges to execute `btrfs` commands.

---

### 🚀 Usage

```sh
ans [flags] <command> [arguments]
```

#### Flags

| Flag | Description |
|------|-------------|
| `-?`, `-h`, `--help` | Show help and usage |
| `-v`, `--version` | Print the current version |
| `-V` | Verbose output — steps, context, status |
| `-T` | Trace mode — PID + per-command step logging |

Flags must be placed **before** the command:

```sh
ans -V snap before-update
ans -T snap test
```

---

#### 1. Create a Snapshot

```sh
ans snap [optional-name]
```

Creates a read-only copy of the current subvolume. If no name is given, defaults to `snap-YYYYMMDD-HHMMSS`. The snapshots directory is created automatically if it does not exist.

```sh
ans snap
ans snap before-update
ans -V snap before-update
ans -T snap test
```

---

#### 2. List Snapshots

```sh
ans list
```

Lists all snapshots with human-readable sizes and timestamps (`ls -lh`).

---

#### 3. Rollback

```sh
ans rollback <snapshot-name>
```

Reverts the current subvolume to a previous state.

**How it works:**

1. Validates the target snapshot exists before touching anything.
2. Deletes the existing `/overlay/current` subvolume.
3. Restores `/overlay/current` from the specified snapshot.

```sh
ans rollback before-update
ans -T rollback before-update
```

---

### 🔥 What's New in v0.0.3

ANS graduates from a simple script to a proper debug/ops tool. Here is what concretely changed:

#### 🧠 1. Process Visibility (`htop` / `ps`)

ANS is now clearly identifiable in process listings:

```
sh ans snap before-update
```

All log output carries full context:

```
[ans pid=1234 cmd=snap] START snapshot: before-update
[ans pid=1234 cmd=snap] DONE snapshot: before-update
```

#### 🧪 2. Trace Mode (`-T`)

```sh
ans -T snap test
```

Emits a trace line before and after every `btrfs` call, including the exit code:

```
[TRACE pid=1234 cmd=snap] EXEC: btrfs subvolume snapshot -r /overlay/current /overlay/snapshots/test
[TRACE pid=1234 cmd=snap] EXIT: btrfs subvolume snapshot ... (rc=0)
```

👉 Perfect for diagnosing hangers — you see exactly which command is blocking and which PID owns it.

#### 📊 3. Verbose Mode (`-V`)

```sh
ans -V snap test
```

Prints each logical step with full context: what is happening, where, and whether it succeeded.

#### 🧯 4. Precise Error Localisation

When a `btrfs` call hangs or fails you now know:

- 🔍 exactly where it hung
- 📌 which command was running
- 🆔 which PID to inspect or kill

#### 🧩 5. Centralised Execution Wrapper (`run`)

All `btrfs` calls go through a single `run` function:

```sh
run btrfs subvolume snapshot ...
```

This is the foundation for everything coming next — timeout hooks, retry logic, abort handling — without touching the command logic itself.

---

### 🛠️ Requirements

- **Filesystem:** Btrfs
- **Dependencies:** `btrfs-progs`, `coreutils` (`date`, `ls`, `mkdir`, `sh`)

---

### 🗺️ Roadmap — what comes next

`v0.0.3` sets the stage. The next logical step is system-level hardening:

- ⏱ **Timeout detection** — abort if `btrfs` hangs beyond a threshold (e.g. 30 s)
- 🧯 **Auto recovery hints** — actionable output when something goes wrong
- 📦 **Snapshot metadata** — per-snapshot `.ans-meta` sidecar files
- 🧭 **Snapshot labelling** — tag snapshots to apk transactions or other events
- 📜 **History log** — persistent audit trail at `/var/log/ans.log`

---

### ⚠️ Safety Note

<small>The `rollback` command is destructive to the current state. It deletes the active `/overlay/current` subvolume before replacing it. Always ensure you have a fresh snapshot of your working state before performing a rollback if you wish to preserve recent changes.</small>

<small>P.S.: Do never forget to read 'the small print'! :)</small>
