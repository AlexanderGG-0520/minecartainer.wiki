# Minecraft Server Runtime – Wiki

Welcome to the documentation for **minecraft-server runtime image**.

This Wiki describes **how this image works**, **why it exists**, and **how to operate it safely in real-world environments** such as Docker Compose and Kubernetes.

If you are looking for a “just run it” image, this project may feel unusual.  
If you are looking for predictability, reproducibility, and long-term world stability, you are in the right place.

---

## Why this project exists

Most Minecraft server images mix installation, configuration, and runtime behavior into a single startup flow.

That approach works well for:
- ephemeral servers
- local testing
- short-lived worlds

However, it becomes problematic when:
- using Persistent Volumes
- running on Kubernetes
- operating modded servers (NeoForge / Fabric / Quilt)
- restarting pods automatically

This project was created to solve one core problem:

> World generation and server state must never change implicitly across restarts.

---

## Core Design Philosophy

### 1. Explicit lifecycle separation

The server lifecycle is split into two clearly defined phases:

Install Phase  
- Purpose: Create the world and its rules  
- Runs: First startup only  

Runtime Phase  
- Purpose: Run the server safely  
- Runs: Every start  

Anything that can affect:
- world generation
- biome rules
- dimension structure

must happen only once.

---

### 2. PVC-first thinking

This image is designed assuming:
- data directories are persistent
- containers are replaceable
- restarts are normal

No hidden re-initialization happens just because a pod restarted.

---

### 3. Declarative configuration

Everything configurable from outside the container is exposed as:
- environment variables
- clearly classified by lifecycle safety

This allows:
- safe GitOps
- predictable rollouts
- easy rollback

---

## Documentation Structure

- Getting Started
- Environment Variables
- Lifecycle Design
- Storage & Persistence
- Features
- FAQ

---

# Getting Started – Quick Start

This page shows the fastest and safest way to start a Minecraft server using this image.

The examples below are intentionally minimal.  
Advanced configuration is covered in later sections.

---

## Prerequisites

- Docker or Docker Compose  
  or
- Kubernetes (optional)
- Persistent storage (recommended)

---

## Minimal Docker Run

Example command:

    docker run -it --rm \
      -p 25565:25565 \
      -e TYPE=paper \
      -e VERSION=1.21.1 \
      -e EULA=true \
      -v ./data:/data \
      ghcr.io/alexandergg-0520/minecraft-server:runtime-jre21

What this does:
- downloads the server on first start
- accepts the EULA
- creates the world once
- stores all data in ./data

---

## Docker Compose Example (Recommended)

Example compose file:

    version: "3.9"

    services:
      minecraft:
        image: ghcr.io/alexandergg-0520/minecraft-server:runtime-jre21
        container_name: minecraft
        ports:
          - "25565:25565"
        environment:
          TYPE: paper
          VERSION: 1.21.1
          EULA: "true"
        volumes:
          - ./data:/data
        restart: unless-stopped

Start the server:

    docker compose up -d

---

## First Startup Behavior

On the first startup only, the install phase runs:

- directory structure is prepared
- server files are downloaded
- the world is generated
- install-only settings are applied

On subsequent restarts:

- the install phase is skipped
- the existing world is reused
- no world-affecting changes occur

This guarantees world stability across restarts.

---

## Data Directory

All server data lives under /data.

Typical layout:

    /data
    ├─ world/
    ├─ server.properties
    ├─ server-icon.png
    ├─ mods/
    ├─ datapacks/
    └─ logs/

Mounting /data as a volume is strongly recommended.

---

## Kubernetes (Minimal Example)

Example Pod manifest:

    apiVersion: v1
    kind: Pod
    metadata:
      name: minecraft
    spec:
      containers:
        - name: minecraft
          image: ghcr.io/alexandergg-0520/minecraft-server:runtime-jre21
          ports:
            - containerPort: 25565
          env:
            - name: TYPE
              value: "paper"
            - name: VERSION
              value: "1.21.1"
            - name: EULA
              value: "true"
          volumeMounts:
            - name: data
              mountPath: /data
      volumes:
        - name: data
          persistentVolumeClaim:
            claimName: minecraft-data

---

## Common First-Time Mistakes

❌ Forgetting persistent storage  
Without a volume, the world will be recreated when the container is replaced.

❌ Mixing install-time and runtime changes  
Changing world-affecting settings after the first startup can cause corruption.

---

## Next Steps

- Environment Variables / Overview  
- Lifecycle Design (Install / Runtime)  
- Storage & Persistence
