# Environment Variables – Overview

This page describes all environment variables used by the server image and how they are grouped by purpose.

These variables control:
- JVM settings  
- Mods / plugins / datapacks / resourcepacks  
- S3/MinIO sync  
- Server behavior  
- And many more  

The list below is directly derived from the actual startup script (`entrypoint.sh`) and grouped logically. :contentReference[oaicite:1]{index=1}

---

## General Principles

Environment variables fall into three basic categories:

1. **Core / Required Variables**  
   Necessary for basic startup (`EULA`, `TYPE`, etc.)

2. **Install-time Variables**  
   These mostly control what content gets installed or synced the first time.

3. **Runtime-safe Variables**  
   Things like JVM memory bounds or optional flags which can be changed without invalidating the server world.

---

## Core / Required

These control fundamental behavior:

```
DATA_DIR                # Where server files and world data live (default: /data)
EULA                    # Must be set to "true" to accept Mojang's EULA
TYPE                    # Server type: vanilla, paper, purpur, fabric, forge, neoforge, etc.
VERSION                 # Minecraft version to install (required for non-vanilla)
```
Without `EULA=true`, the server cannot start. :contentReference[oaicite:2]{index=2}

---

## JVM / Performance

```
JVM_XMS                 # Initial JVM heap size (default: 512M)
JVM_XMX                 # Max JVM heap size (default: 512M)
JVM_GC                  # GC algorithm (G1, ZGC, etc.)
JVM_USE_CONTAINER_SUPPORT # Should JVM detect container limits?
JVM_EXTRA_ARGS         # Extra flags passed to the JVM
JVM_ARGS_FILE          # Path for a raw JVM args file
```
These let you tune performance and memory behavior. :contentReference[oaicite:3]{index=3}

---

## Mods / Plugins / Datapacks / Resourcepacks

These control mod and content sync behavior:

```
MODS_ENABLED
MODS_S3_PREFIX
MODS_SYNC_ONCE
MODS_REMOVE_EXTRA

PLUGINS_ENABLED
PLUGINS_S3_PREFIX
PLUGINS_SYNC_ONCE
PLUGINS_REMOVE_EXTRA

DATAPACKS_ENABLED
DATAPACKS_S3_PREFIX
DATAPACKS_SYNC_ONCE
DATAPACKS_REMOVE_EXTRA

RESOURCEPACKS_ENABLED
RESOURCEPACKS_S3_PREFIX
RESOURCEPACKS_SYNC_ONCE
RESOURCEPACKS_REMOVE_EXTRA
RESOURCEPACKS_AUTO_APPLY
RESOURCEPACK_REQUIRED
```

✔ Sync behavior logic (MinIO prefixes, removal policy, etc.) controlled via these flags.  
✔ Defaults exist so everything is enabled with sync-once semantics unless you change them. :contentReference[oaicite:4]{index=4}

---

## Input / External Folders

```
INPUT_MODS_DIR
INPUT_PLUGINS_DIR
INPUT_CONFIG_DIR
INPUT_DATAPACKS_DIR
INPUT_RESOURCEPACKS_DIR
```

These let you mount local content directly rather than using sync. :contentReference[oaicite:5]{index=5}

---

## Experimental / Optional

There are a few feature flags for experimental enhancements:

```
ENABLE_C2ME                       # Experimental performance mod flag
ENABLE_C2ME_HARDWARE_ACCELERATION
I_KNOW_C2ME_IS_EXPERIMENTAL
```

These require explicit consent (avoids silent instability). :contentReference[oaicite:6]{index=6}

---

## Summary Table (Alphabetical, Useful for Reference)

For easier navigation and completion of the detailed reference pages later, here’s a quick alphabetical list:

```
CONFIGS_ENABLED
CONFIGS_S3_PREFIX
CONFIGS_SYNC_ONCE
CONFIGS_REMOVE_EXTRA
DATAPACKS_ENABLED
DATAPACKS_S3_PREFIX
DATAPACKS_SYNC_ONCE
DATAPACKS_REMOVE_EXTRA
EULA
GID
INPUT_CONFIG_DIR
INPUT_DATAPACKS_DIR
INPUT_MODS_DIR
INPUT_PLUGINS_DIR
INPUT_RESOURCEPACKS_DIR
JAVA_MAJOR
JAVA_VERSION_RAW
JAVA_VENDOR
JVM_ARGS_FILE
JVM_EXTRA_ARGS
JVM_GC
JVM_USE_CONTAINER_SUPPORT
JVM_XMS
JVM_XMX
MODS_ENABLED
MODS_REMOVE_EXTRA
MODS_S3_PREFIX
MODS_SYNC_ONCE
PLUGINS_ENABLED
PLUGINS_REMOVE_EXTRA
PLUGINS_S3_PREFIX
PLUGINS_SYNC_ONCE
RUNTIME_ARCH_NORM
RUNTIME_CONTAINER
RUNTIME_GPU
RESOURCEPACK_REQUIRED
RESOURCEPACKS_AUTO_APPLY
RESOURCEPACKS_ENABLED
RESOURCEPACKS_REMOVE_EXTRA
RESOURCEPACKS_S3_PREFIX
RESOURCEPACKS_SYNC_ONCE
S3_ACCESS_KEY
S3_ENDPOINT
S3_SECRET_KEY
TYPE
UID
VERSION
```

This table can be expanded into a proper reference table in future wiki pages (with descriptions, defaults, and examples).

---

## Why this matters

The way variables are consumed in `entrypoint.sh` shows:

- Some variables control the installation lifecycle (`MODS_*`, `PLUGINS_*`, etc.)
- Some tune performance (`JVM_*`)
- Some are completely safe to update after world creation  
  → Changing them won’t mutate the world state

This separation gives predictable behavior in ephemeral environments like Kubernetes. :contentReference[oaicite:7]{index=7}

---

## Next Documentation Pages

**Core Settings** — What each variable *means*  
**Install-time Variables** — How they affect first startup  
**Runtime-safe Variables** — What you can change safely  
**Experimental / Optional Features**

