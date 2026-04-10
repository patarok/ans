# ANS (Atomic Next-State)

## A minimalist Btrfs snapshot manager.

**ANS** is a lightweight shell script designed to manage read-only snapshots and rollbacks for Btrfs subvolumes. It simplifies the process of capturing system states and restoring them quickly using Btrfs's native copy-on-write capabilities.

    
### ⚙️ Configuration

The script assumes a specific directory structure under /overlay. Ensure your Btrfs filesystem is mounted and organized as follows:

    /overlay/current: The active, writable subvolume.

    /overlay/snapshots: The directory where read-only backups are stored.

    [!IMPORTANT]
    This script requires root privileges to execute btrfs commands.

### 🚀 Usage
#### 1. Create a Snapshot

Create a read-only copy of your current subvolume.
Bash

ans snap [optional-name]

    If no name is provided, it defaults to a timestamp: snap-YYYYMMDD-HHMMSS.

#### 2. List Snapshots

View all available snapshots stored in the snapshot directory.
Bash

ans list

#### 3. Rollback

Revert the current subvolume to a previous state.
Bash

ans rollback <snapshot-name>

***How it works:***

    Deletes the existing /overlay/current subvolume.

    Creates a new writable subvolume at /overlay/current based on the specified read-only snapshot.

### 🛠️ Requirements

    Filesystem: Btrfs

    Dependencies: btrfs-progs, coreutils (date, ls, sh)

##### ⚠️ Safety Note

<small>
The rollback command is destructive to the current state. It deletes the active /overlay/current subvolume before replacing it. Always ensure you have a fresh snapshot of your working state before performing a rollback if you wish to preserve recent changes.</small>  
  
<small>  
P.S.: Do never forget to read 'the small print'! :)
