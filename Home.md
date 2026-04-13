# Minecraft Server Wiki

A **minimal, explicit, and predictable** Minecraft server runtime for Docker and Kubernetes.

This project is designed for operators who care about:

* performance
* operational clarity
* persistent-volume safety
* explicit behavior over hidden convenience

It is **not** designed to be beginner-oriented or “magically self-healing.”

* * *

# What this project is

This runtime is built around a simple idea:

> installation and runtime are different phases, and they should be treated differently.

That design affects almost everything in this image:

* how files are installed
* how persistent data is protected
* how destructive operations are gated
* how server configuration is applied
* how Paper / Velocity / modded runtimes are handled

This image is especially suited for:

* Kubernetes / GitOps environments
* servers backed by PVCs
* performance-sensitive or long-lived worlds
* operators who want predictable startup behavior
* advanced Paper / Fabric / Forge / NeoForge / Velocity setups

* * *

# What this project is not

This image is intentionally **not**:

* beginner-friendly
* auto-repairing
* “one image that hides all Minecraft differences”
* optimized for people who do not want to understand their runtime
* a clone of convenience-first images

If you want a container that silently rewrites everything until it boots, this is the wrong project.

* * *

# Core design principles

## 1. Explicit behavior

The runtime should do what you told it to do.

It should not quietly mutate important state unless that behavior is explicitly part of the design.

## 2. PVC safety first

Persistent data is treated as valuable.

Plugin state, world data, generated configs, and server-side runtime artifacts should not be casually destroyed during normal restarts.

## 3. Install phase and runtime phase are separate

The container performs installation/setup work first, then starts the actual server runtime.

That separation makes behavior easier to reason about and reduces accidental drift.

## 4. Different server types are actually different

Paper, Fabric, Forge, NeoForge, Velocity, and vanilla do not all behave the same.

This project does not pretend they do.

## 5. Fail fast over silent corruption

If required input is missing or a destructive operation is unsafe, the runtime should stop clearly instead of guessing.

* * *

# Current runtime highlights

The current implementation includes the following major behaviors.

## Multi-Java runtime support

The image family currently supports:

* Java 8
* Java 11
* Java 17
* Java 21
* Java 25
* Java 25 GPU runtime

This allows better alignment with the actual Java requirements of different Minecraft ecosystems.

## Configurable log timestamps

Runtime logging supports configurable timestamp formatting and timezone selection.

Relevant environment variables include:

* `LOG_TZ`
* `LOG_TS_FORMAT`

This is useful in Kubernetes and other environments where container logs are a primary operational interface.

## Safer `server.properties` bootstrap

`server.properties` generation now depends on server type.

Examples:

* Paper / Purpur / vanilla bootstrap through `server.jar`
* Fabric bootstraps through `fabric-server-launch.jar`
* Forge / NeoForge bootstrap through `run.sh`
* Velocity skips `server.properties` entirely

This matters because not all server types have the same bootstrap path.

## Velocity installation via PaperMC Fill v3

Velocity resolution now follows newer Fill v3 behavior rather than older assumptions.

This improves support for modern build/channel handling.

## Paper / Velocity proxy automation

The runtime can generate or patch proxy-related configuration from environment variables.

That includes:

* `velocity.toml`
* `paper-global.yml`
* legacy `paper.yml`
* `spigot.yml`

## Safer plugin synchronization and activation

Plugin handling is designed to avoid casually destroying persistent runtime state.

In general:

* `.jar` files are updated intentionally
* non-jar plugin data is treated more conservatively
* `.paper-remapped/` is explicitly protected

## Safer world reset flow

World reset behavior is gated through an explicit flag file and now includes flag age handling.

This reduces the risk of stale destructive requests being executed later by accident.

* * *

# Recommended reading order

If this is your first time reading the Wiki, use this order.

## 1. Getting Started

Start here if you want the shortest safe path to running the image.

Read this first before copying random environment variables.

## 2. Lifecycle Design

This is the most important page in the entire Wiki.

It explains:

* install phase vs runtime phase
* why some behavior is intentionally strict
* why persistence safety matters
* why some configuration is one-time and some is repeatable

If you skip this page, you will probably misunderstand the image.

## 3. Environment Variables

Read this after lifecycle design.

This explains which variables affect:

* install-time behavior
* runtime behavior
* server properties
* proxy configuration
* storage-backed content
* optional integrations

## 4. Storage & Persistence

Read this before using PVC-backed worlds in production.

This page should explain:

* what is expected to persist
* what is safe to regenerate
* what should not be overwritten casually
* how the runtime treats world, plugins, configs, and resource data

## 5. World Reset Mechanism

Read this before attempting any destructive reset workflow.

This runtime does not treat world deletion as a casual toggle.

## 6. Proxy Integration

Read this if you use:

* Velocity
* Paper behind Velocity
* forwarding secrets
* generated proxy config
* forced hosts or multi-backend layouts

## 7. Recent Runtime Changes

Read this if the Wiki page you are on seems older than the current runtime behavior.

This page should track implementation changes that landed after the earlier design documentation was written.

* * *

# Documentation structure

A practical Wiki structure should look like this.

## Essential pages

* Home
* Getting Started
* Lifecycle Design
* Environment Variables
* Storage & Persistence
* World Reset Mechanism
* FAQ

## Strongly recommended pages

* Recent Runtime Changes
* Proxy Integration (Paper / Velocity)
* Plugin Sync and Activation Safety
* Server Type Notes
* Kubernetes Operation Notes

* * *

# Important operational notes

## This image prefers clarity over convenience

A lot of “why doesn’t it just auto-fix this?” questions have the same answer:

because auto-fixing often means silently mutating persistent state.

That is exactly what this project tries to avoid.

## Persistent data is not disposable by default

Generated files, plugin state, world files, and runtime artifacts often exist for a reason.

This image tries to distinguish between:

* content that should be seeded
* content that should be overwritten
* content that should be left alone
* content that should only be destroyed through an explicit reset path

## Not every environment variable is equal

Some variables are safe to apply repeatedly.

Some are install-time only.

Some are destructive.

Some exist only for specific server families.

If you treat them all like interchangeable startup flags, you will eventually break something.

* * *

# FAQ-style blunt answers

## “Why is this stricter than other images?”

Because strictness is part of the value proposition.

This project is for operators who want to know what the runtime is doing.

## “Why doesn’t it automatically regenerate everything?”

Because regeneration is often just deletion with nicer wording.

That is dangerous on persistent volumes.

## “Why does server type matter so much?”

Because Minecraft server ecosystems are inconsistent.

A single fake abstraction over all of them usually becomes fragile.

## “Can I use this casually on a local machine?”

Yes, but that is not the main target.

The design is most valuable in persistent and operationally sensitive environments.

* * *

# Next step

Start with:

**Getting Started**

Then read:

**Lifecycle Design**

After that:

**Environment Variables**