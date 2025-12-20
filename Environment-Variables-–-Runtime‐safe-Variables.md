# Environment Variables – Runtime-safe Variables

This page documents **runtime-safe environment variables**.

These variables affect **how the server runs**, not **what the world is**.

They are:
- evaluated on every startup
- safe to change between restarts
- suitable for GitOps-style workflows

---

## Design Rule

> Runtime-safe variables must never influence world generation or structure.

If changing a variable can alter:
- terrain
- biome layout
- dimension rules

then it does **not** belong on this page.

---

## JVM Memory & Performance

These variables control JVM behavior and performance tuning.

### Variables

```
JVM_XMS
JVM_XMX
JVM_GC
JVM_USE_CONTAINER_SUPPORT
JVM_EXTRA_ARGS
JVM_ARGS_FILE
```

### Behavior

- Applied on every startup
- Passed directly to the Java process
- Do not affect saved world data

### Notes

- Safe to tune based on hardware
- Recommended to adjust when scaling nodes
- Ideal for performance experiments

---

## Server Runtime Configuration

These variables affect server operation but not world structure.

### Examples

```
MAX_PLAYERS
VIEW_DISTANCE
SIMULATION_DISTANCE
MOTD
```

### Behavior

- Translated into server.properties or equivalent
- Applied at startup
- Safe to modify and restart

---

## RCON

Controls remote console access.

### Variables

```
ENABLE_RCON
RCON_PASSWORD
RCON_PORT
```

### Behavior

- Enables or disables RCON
- Does not affect world data
- Useful for automation and monitoring

### Notes

Rotate RCON credentials freely as needed.

---

## Runtime Feature Toggles

Optional flags affecting runtime behavior.

### Examples

```
RESOURCEPACKS_AUTO_APPLY
RESOURCEPACK_REQUIRED
```

### Behavior

- Affect client behavior
- Do not modify the world
- Safe to toggle between restarts

---

## Container / Platform Integration

These variables adapt the server to its execution environment.

### Variables

```
UID
GID
RUNTIME_CONTAINER
RUNTIME_ARCH_NORM
RUNTIME_GPU
```

### Behavior

- Affect permissions or logging
- Automatically detected in most cases
- Safe for runtime use

Users should not override auto-detected RUNTIME_* values.

---

## What Is Explicitly NOT Runtime-safe

The following are **not** runtime-safe and are listed here intentionally:

- Mods
- Datapacks
- World seeds
- World type
- Server implementation (TYPE)
- Minecraft version (VERSION)

If you need to change these, you must reset the world.

---

## Summary: Runtime-safe Variable Rules

- Safe to change between restarts
- Do not affect world generation
- Designed for automation and scaling
- Ideal for Kubernetes and GitOps

If a variable feels “maybe safe”, it probably is **not**.

---

## Next Pages

- Advanced / Experimental Variables  
- Lifecycle Design (Install Phase / Runtime Phase)  
- World Reset Mechanism

