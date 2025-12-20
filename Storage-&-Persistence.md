# Storage & Persistence

This page explains **how data is stored**, **what must be persistent**, and **how storage interacts with the lifecycle design**.

This image is designed with a single assumption:

> Containers are ephemeral.  
> Data is persistent.

Everything follows from that.

---

## Core Principle

All important data lives under **one directory**:

```
/data
```

This directory must be backed by persistent storage:
- Docker volume
- bind mount
- Kubernetes PersistentVolumeClaim (PVC)

If `/data` is not persistent, **nothing is safe**.

---

## Data Directory Layout

Typical layout inside `/data`:

```
/data
├─ world/                 # Main world data
├─ world_nether/
├─ world_the_end/
│
├─ server.properties      # Generated / managed config
├─ eula.txt
├─ server-icon.png
│
├─ mods/
├─ plugins/
├─ datapacks/
├─ resourcepacks/
│
├─ logs/
└─ reset-world.flag       # Only present during reset
```

### Key Observations

- Everything that defines the world lives here
- No hidden state exists outside `/data`
- Container filesystem is considered disposable

---

## Persistent vs Ephemeral Data

### Must Be Persistent

These **must** survive restarts and rescheduling:

- world data
- dimension data
- mod/plugin/datapack files
- server configuration
- server icon
- install artifacts

These are all stored under `/data`.

---

### Ephemeral by Design

These are **not** required to persist:

- container filesystem
- temporary download caches
- runtime process state
- logs (optional, but recommended to persist)

If the container disappears, these are expected to vanish.

---

## PVC Strategy (Kubernetes)

### Recommended Setup

- One PVC per server
- Mounted at `/data`
- ReadWriteOnce (RWO) access mode
- Storage class appropriate for latency-sensitive workloads

### Why One PVC Per Server

- Worlds are not shareable safely
- Concurrent writes are dangerous
- Simplicity beats cleverness

High availability is achieved via **restartability**, not multi-writer access.

---

## Pod Restart Scenarios

The following events are safe:

- pod restart
- node drain
- image upgrade
- rescheduling to another node

Because:
- `/data` persists
- install phase is skipped
- runtime phase is deterministic

The world remains unchanged.

---

## What Never Triggers Data Changes

The following **must not** mutate `/data`:

- pod restart
- container replacement
- image tag update
- runtime-safe env changes

If any of these change the world, it is a bug.

---

## Backups

### Recommended Backup Targets

Back up at least:

- `/data/world`
- `/data/world_nether`
- `/data/world_the_end`
- `/data/mods`
- `/data/datapacks`

Backing up the entire `/data` directory is safest.

---

### Backup Timing

- Stop the server for clean backups  
  **or**
- Use filesystem-level snapshots if supported

Never back up while a reset is in progress.

---

## Migration Between Nodes or Clusters

Migration is simple:

1. Stop the server
2. Copy `/data` to the new location
3. Attach the volume to a new container / pod
4. Start the server

Because:
- no absolute paths are baked in
- no container-local state exists
- lifecycle logic adapts automatically

---

## Interaction with World Reset

A world reset:
- removes world directories
- reuses the same `/data` volume
- keeps configuration and structure intact

Storage is reused, but **the universe is recreated**.

This avoids:
- leftover files
- partial resets
- manual cleanup errors

---

## Common Storage Anti-Patterns

❌ Running without a volume  
❌ Sharing a single PVC across multiple servers  
❌ Modifying `/data` while the server is running  
❌ Expecting image updates to migrate data automatically  

---

## Mental Model

Think of storage like this:

- `/data` is the universe
- containers are temporary observers
- worlds live longer than pods

As long as `/data` survives, the server survives.

---

## Related Pages

- Lifecycle Design – Install Phase / Runtime Phase  
- World Reset Mechanism  
- Environment Variables – Install-time Variables

