# Minecraft Server Runtime – Wiki

Welcome to the documentation for **minecraft-server runtime image**.

This Wiki describes **how this image works**, **why it exists**, and **how to operate it safely in real-world environments** such as Docker Compose and Kubernetes.

If you are looking for a _“just run it”_ image, this project may feel unusual.  
If you are looking for **predictability, reproducibility, and long-term world stability**, you are in the right place.

---

## Why this project exists

Most Minecraft server images mix **installation**, **configuration**, and **runtime behavior** into a single startup flow.

That approach works well for:
- ephemeral servers
- local testing
- short-lived worlds

However, it becomes problematic when:
- using **Persistent Volumes**
- running on **Kubernetes**
- operating **modded servers (NeoForge / Fabric / Quilt)**
- restarting pods automatically

This project was created to solve one core problem:

> **World generation and server state must never change implicitly across restarts.**

---

## Core Design Philosophy

### 1. Explicit lifecycle separation

The server lifecycle is split into two clearly defined phases:

| Phase | Purpose | When it runs |
|------|--------|--------------|
| **Install Phase** | Create the world and its rules | First startup only |
| **Runtime Phase** | Run the server safely | Every start |

Anything that can affect:
- world generation
- biome rules
- dimension structure

**must happen only once**.

---

### 2. PVC-first thinking

This image is designed assuming:
- data directories are **persistent**
- containers are **replaceable**
- restarts are **normal**

No hidden re-initialization happens just because a pod restarted.

---

### 3. Declarative configuration

Everything configurable from outside the container is exposed as:
- **environment variables**
- clearly classified by lifecycle safety

This allows:
- safe GitOps
- predictable rollouts
- easy rollback

---

## Documentation Structure

Use this Wiki in the following order:

### Getting Started
Learn how to run the image quickly.

- Quick Start
- Docker Compose example
- Kubernetes example

---

### Environment Variables
Complete reference of all supported environment variables.

- Overview (how variables are classified)
- Core settings
- Install-time only variables
- Runtime-safe variables
- Advanced / experimental options

---

### Lifecycle Design
The most important section.

- Install Phase
- Runtime Phase
- Why this separation exists
- Real failure examples (world corruption)

---

### Storage & Persistence
How data is laid out and protected.

- Directory structure
- PVC / volume strategy
- World reset mechanism

---

### Features
Optional but powerful automation features.

- Server icon automation
- Resource pack synchronization
- Mod / datapack handling
- RCON support

---

### FAQ
Common questions and comparisons.

- Differences vs itzg/minecraft-server
- Common pitfalls
- Troubleshooting

---

## Who this project is for

This project is ideal if you:

- run Minecraft servers on **Kubernetes**
- care about **world integrity**
- operate **modded servers**
- prefer **explicit behavior over magic**
- want infrastructure you can reason about

It may be overkill if you:
- just want a temporary server
- frequently regenerate worlds
- prefer minimal configuration

---

## Next step

Start here **Getting Started / Quick Start**

Or, if you want to understand the design deeply:  
**Lifecycle Design**

