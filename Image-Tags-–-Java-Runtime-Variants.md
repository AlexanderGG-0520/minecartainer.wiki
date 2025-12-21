# Image Tags – Java Runtime Variants

This page explains the available **image tags** and how to choose the correct one.

All tags share the same:
- entrypoint logic
- lifecycle design
- environment variable behavior

They differ **only in the Java runtime they provide**.

---

## Tag Overview

Available runtime tags:

- `runtime-jre8`
- `runtime-jre11`
- `runtime-jre17`
- `runtime-jre21`
- `runtime-jre25`
- `runtime-jre25-gpu`

Each tag bundles a specific Java Runtime Environment (JRE).

---

## Design Philosophy

> Java version selection is an **infrastructure concern**,  
> not a gameplay or world concern.

Therefore:
- Java version is chosen via image tag
- Java version changes **do not trigger world resets**
- Behavior remains explicit and reproducible

---

## `runtime-jre8`

### Description

Provides **Java 8**, primarily for legacy compatibility.

### Typical Use Cases

- Very old Forge versions
- Legacy modpacks
- Historical or archival servers

### Notes

- Java 8 is end-of-life
- Performance and security are limited
- Use only if absolutely required

---

## `runtime-jre11`

### Description

Provides **Java 11**, a long-term support release.

### Typical Use Cases

- Older Paper / Fabric servers
- Conservative production environments
- Mods not yet compatible with newer Java

### Notes

- Stable and well-supported
- Limited modern JVM features compared to newer releases

---

## `runtime-jre17`

### Description

Provides **Java 17**, the most common baseline for modern Minecraft.

### Typical Use Cases

- Minecraft 1.18+
- Fabric / Quilt
- Most modern modded servers

### Notes

- Widely recommended
- Excellent balance of stability and performance
- Default choice for many setups

---

## `runtime-jre21`

### Description

Provides **Java 21 (LTS)**.

### Typical Use Cases

- Minecraft 1.20.5+
- NeoForge-based servers
- Performance-focused environments

### Notes

- Officially supported by Mojang for newer versions
- Better GC and JIT improvements
- Strongly recommended for new worlds

---

## `runtime-jre25`

### Description

Provides **Java 25**.

### Typical Use Cases

- Experimental setups
- Testing future JVM performance
- Early adopters

### Notes

- Not an LTS release
- Compatibility depends on mods
- Use only if you understand the risks

---

## `runtime-jre25-gpu`

### Description

Provides **Java 25 with GPU support enabled**.

This image includes:
- NVIDIA CUDA-compatible runtime
- GPU device detection logic
- JVM flags suitable for GPU-enabled workloads

### Typical Use Cases

- Experimental GPU-accelerated mods
- Offloading computation-heavy tasks
- Research or benchmarking

### Notes

- Requires NVIDIA GPU
- Requires proper container runtime (e.g. nvidia-container-toolkit)
- GPU usage is **opt-in**, not automatic

This tag does **not** make vanilla Minecraft faster by itself.

---

## Choosing the Right Tag

### Quick Recommendations

- **Most users**  
  → `runtime-jre21`

- **Modern modded servers (NeoForge)**  
  → `runtime-jre21`

- **Legacy modpacks**  
  → `runtime-jre8` or `runtime-jre11`

- **Experimental / future testing**  
  → `runtime-jre25`

- **GPU experiments**  
  → `runtime-jre25-gpu`

---

## Important Notes

- Switching image tags does **not** reset the world
- Java incompatibility can still prevent startup
- Always verify mod compatibility with your chosen Java version

If startup fails after changing tags:
- check logs
- confirm Java compatibility
- revert to the previous tag if needed

---

## Mental Model

Think of image tags like this:

- The world lives in `/data`
- The container provides the tools to run it
- Changing tools does not rewrite the universe

As long as the JVM can run the server, the world remains intact.

---

## Related Pages

- Lifecycle Design – Install Phase / Runtime Phase  
- Environment Variables – Runtime-safe Variables  
- FAQ – Differences and Common Pitfalls

