# Lifecycle Design – Install Phase / Runtime Phase

This page explains the **core lifecycle design** of this Minecraft server image.

Understanding this design is critical for:
- safe operation with Persistent Volumes
- modded servers (NeoForge / Fabric / Quilt)
- Kubernetes environments
- long-lived worlds

---

## The Core Problem

Minecraft servers assume this:

- the world is created once
- world rules never change
- restarts do not alter generation behavior

Container platforms assume this:

- containers are disposable
- restarts are normal
- startup scripts may run many times

When these assumptions collide, subtle and destructive bugs appear.

This project exists to **separate concerns explicitly**.

---

## Lifecycle Overview

The server lifecycle is split into **two strictly separated phases**:

1. **Install Phase** – Define the world  
2. **Runtime Phase** – Run the world  

They are never mixed.

---

## Install Phase

### Purpose

The install phase is responsible for **defining the world and its rules**.

It answers questions like:
- What mods exist?
- What datapacks are applied?
- What generation rules are used?
- What server implementation and version are chosen?

Once this phase completes successfully, the world is considered **immutable**.

---

### When It Runs

The install phase runs **only if one of the following is true**:

- the world does not exist yet
- an explicit world reset is requested

It does **not** run:
- on normal restarts
- on pod rescheduling
- on container replacement

---

### What Happens During Install Phase

Typical actions include:

- directory structure creation
- EULA handling
- server binary download
- mod / plugin / datapack synchronization
- resource pack setup
- initial configuration placement
- server icon installation

All of this happens **before the first server launch**.

---

### What Must Never Happen Here

- reacting to runtime-only variables
- re-applying install logic on every restart
- “helpfully” fixing things automatically

The install phase must be **boring, deterministic, and explicit**.

---

## Runtime Phase

### Purpose

The runtime phase is responsible for **running the already-defined world safely**.

It answers questions like:
- How much memory should the JVM use?
- How many players are allowed?
- What is the MOTD?
- Is RCON enabled?

It must **never redefine the world**.

---

### When It Runs

The runtime phase runs:

- on every startup
- on every restart
- on every container replacement

This is expected and safe.

---

### What Happens During Runtime Phase

Typical actions include:

- applying runtime-safe configuration
- generating JVM arguments
- validating permissions
- launching the server process

No files that define world structure are modified here.

---

### What Must Never Happen Here

- changing mods or datapacks
- altering world generation rules
- syncing install-time content
- mutating server structure

If runtime changes affect world behavior, the design has failed.

---

## Why This Separation Exists

### Real Failure Mode (Modded Servers)

In NeoForge and Fabric environments, world generation rules are often:

- code-driven
- data-driven
- order-dependent

Re-applying mods or datapacks on restart can cause:

- biome seams
- diagonal chunk splits
- mismatched structures
- corrupted dimensions

These issues often appear **hours or days later**.

They are almost impossible to debug after the fact.

---

### Why “Just Restart” Is Dangerous

On Kubernetes:
- pods restart automatically
- nodes may be replaced
- scheduling is nondeterministic

If install logic runs on every restart:
- the world silently mutates
- corruption becomes inevitable

This design makes restarts **boring and safe**.

---

## Explicit World Reset

World resets are never automatic.

To change install-time behavior, you must:
- explicitly request a world reset
- accept that the world will be recreated
- understand that data loss is intentional

This makes destructive actions:
- visible
- auditable
- deliberate

---

## Mental Model

Think of the lifecycle like this:

- Install Phase:  
  “Create the universe.”

- Runtime Phase:  
  “Live inside it.”

Once the universe exists, its laws do not change.

---

## Summary

- Install Phase defines the world
- Runtime Phase runs the world
- The boundary is strict
- Safety beats convenience
- Explicit behavior beats magic

This design trades short-term convenience for long-term stability.

---

## Related Pages

- Environment Variables – Install-time Variables  
- Environment Variables – Runtime-safe Variables  
- World Reset Mechanism

