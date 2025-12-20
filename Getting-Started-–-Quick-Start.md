# Getting Started – Quick Start

This page shows the **fastest and safest way** to start a Minecraft server using this image.

The examples below are intentionally minimal.  
Advanced configuration is covered in later sections.

---

## Prerequisites

- Docker or Docker Compose  
  **or**
- Kubernetes (optional)
- Persistent storage (recommended)

---

## Minimal Docker Run

The simplest possible way to start a server:

```bash
docker run -it --rm \
  -p 25565:25565 \
  -e TYPE=paper \
  -e VERSION=1.21.1 \
  -e EULA=true \
  -v ./data:/data \
  ghcr.io/alexandergg-0520/minecraft-server:runtime-jre21
