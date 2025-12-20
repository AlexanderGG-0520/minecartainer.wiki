# Environment Variables – Core Settings

This page documents the **core environment variables** required for basic server operation.

These variables define:
- what kind of server is launched
- where data is stored
- which Java runtime is used
- whether startup is allowed at all

They are evaluated very early in the startup process.

---

## DATA_DIR

```
DATA_DIR=/data
```

Defines the root directory where **all server data** is stored.

This includes:
- world data
- configuration files
- mods / plugins / datapacks
- logs
- generated artifacts (server-icon.png, eula.txt, etc.)

### Notes

- Defaults to `/data`
- Must be writable
- Should be backed by persistent storage (PVC / volume)

Changing this after first startup is **not supported**.

---

## EULA

```
EULA=true
```

Explicitly accepts Mojang’s EULA.

### Behavior

- If not set to `true`, startup is aborted immediately
- The server will not download or generate anything
- This is a hard safety gate

This mirrors vanilla Minecraft behavior but makes it explicit and declarative.

---

## TYPE

```
TYPE=paper
```

Specifies which server implementation to install and run.

### Common values

- `vanilla`
- `paper`
- `purpur`
- `fabric`
- `quilt`
- `forge`
- `neoforge`
- `mohist`
- `taiyitist`
- `youer`

### Notes

- This variable controls **installer logic**
- Changing it after the world exists is **strongly discouraged**
- Some types imply mod/plugin support differences

In practice, `TYPE` should be treated as **install-time fixed**.

---

## VERSION

```
VERSION=1.21.1
```

Specifies the Minecraft version to install.

### Behavior

- Used during the install phase
- Determines which server binaries are downloaded
- Affects compatibility with mods and plugins

Changing this after world creation may:
- fail startup
- corrupt the world
- cause silent incompatibilities

Treat this as **install-time only**.

---

## UID / GID

```
UID=1000
GID=1000
```

Controls the user and group ID used to run the server process.

### Purpose

- Avoids permission issues on mounted volumes
- Matches host filesystem ownership
- Required for secure multi-user environments

### Notes

- Applied early during startup
- Does not affect world logic
- Safe to adjust if permissions require it

---

## JAVA_VENDOR

```
JAVA_VENDOR=temurin
```

Selects the Java distribution.

### Typical values

- `temurin`
- `zulu`
- `corretto`
- `oracle` (if available)

This variable is mainly informational unless multiple vendors are bundled.

---

## JAVA_MAJOR / JAVA_VERSION_RAW

```
JAVA_MAJOR=21
JAVA_VERSION_RAW=21.0.1+12
```

Expose detected Java runtime information.

### Notes

- Set automatically by the runtime
- Intended for logging and diagnostics
- Not meant to be user-controlled

Useful when debugging mod or JVM compatibility issues.

---

## RUNTIME_* Variables

```
RUNTIME_CONTAINER
RUNTIME_ARCH_NORM
RUNTIME_GPU
```

These variables describe the detected runtime environment.

### Examples

- container vs bare-metal
- architecture normalization (amd64 / arm64)
- GPU availability

They are:
- auto-detected
- read-only
- used internally for conditional behavior

Users should not override these.

---

## Summary: Core Variable Safety

| Variable | Change after first start |
|--------|--------------------------|
| DATA_DIR | ❌ Not supported |
| EULA | ⚠ Required but safe |
| TYPE | ❌ Dangerous |
| VERSION | ❌ Dangerous |
| UID / GID | ⚠ With care |
| JAVA_* | ❌ Read-only |
| RUNTIME_* | ❌ Read-only |

---

## Next Pages

- Install-time Variables  
- Runtime-safe Variables  
- Advanced / Experimental Variables

