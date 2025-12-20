# Environment Variables – Install-time Variables

This page documents **install-time environment variables**.

These variables define **what the world is made of**.

They are applied:
- only during the install phase
- only when the world does not yet exist
- or when an explicit world reset is requested

They are **ignored on normal restarts**.

---

## Design Rule (Very Important)

> If a variable can change world generation or server structure,  
> it must never be applied implicitly after the first startup.

Changing install-time variables without resetting the world is a
**guaranteed path to corruption** in modded environments.

---

## MODS_*

Controls mod installation and synchronization.

### Variables

```
MODS_ENABLED
MODS_S3_PREFIX
MODS_SYNC_ONCE
MODS_REMOVE_EXTRA
```

### Behavior

- Mods are synchronized **before first world creation**
- Sync source can be:
  - S3 / MinIO (via prefix)
  - input directory (see INPUT_* variables)
- Mods are not re-applied on normal restarts

### Notes

- Changing the mod set after world creation is unsafe
- Especially critical for NeoForge / Fabric worldgen mods
- MODS_SYNC_ONCE defaults to safe behavior

Treat the mod list as **immutable per world**.

---

## PLUGINS_*

Controls plugin installation (Paper / Purpur).

### Variables

```
PLUGINS_ENABLED
PLUGINS_S3_PREFIX
PLUGINS_SYNC_ONCE
PLUGINS_REMOVE_EXTRA
```

### Behavior

- Plugins are installed during the install phase
- Plugin directories are prepared before server launch

### Notes

- Plugins usually affect runtime behavior
- However, plugin *presence* can affect world logic
- For consistency, plugin installation is install-time

Runtime config changes should live in plugin config files instead.

---

## DATAPACKS_*

Controls datapack installation.

### Variables

```
DATAPACKS_ENABLED
DATAPACKS_S3_PREFIX
DATAPACKS_SYNC_ONCE
DATAPACKS_REMOVE_EXTRA
```

### Behavior

- Datapacks are installed **before world creation**
- Worldgen-affecting datapacks are locked after install

### Notes

This is one of the most dangerous categories to modify incorrectly.

Re-applying datapacks after the world exists can cause:
- mismatched chunk rules
- broken structures
- silent terrain corruption

Datapacks are **install-time by definition**.

---

## RESOURCEPACKS_*

Controls server resource pack setup.

### Variables

```
RESOURCEPACKS_ENABLED
RESOURCEPACKS_S3_PREFIX
RESOURCEPACKS_SYNC_ONCE
RESOURCEPACKS_REMOVE_EXTRA
RESOURCEPACKS_AUTO_APPLY
RESOURCEPACK_REQUIRED
```

### Behavior

- Resource packs are downloaded during install
- SHA1 is computed once
- server.properties is updated accordingly

### Notes

- Resource packs do not affect world generation
- However, their setup modifies server configuration
- For predictability, they are installed once

Updating the resource pack requires explicit action.

---

## CONFIGS_*

Controls server-side configuration sync.

### Variables

```
CONFIGS_ENABLED
CONFIGS_S3_PREFIX
CONFIGS_SYNC_ONCE
CONFIGS_REMOVE_EXTRA
```

### Behavior

- Initial configuration files are synced during install
- Prevents partial or missing configs on first boot

### Notes

Runtime changes should be done via mounted volumes or GitOps,
not by re-running install-time sync implicitly.

---

## SERVER ICON

Controls server icon setup.

### Variables

```
SERVER_ICON_URL
```

### Behavior

- Icon is downloaded during install
- Saved as server-icon.png in DATA_DIR
- Applied on first server start

### Notes

- Minecraft only reads the icon at startup
- Re-downloading on every restart is unnecessary
- Existing server-icon.png is never overwritten automatically

This makes icon setup **predictable and PVC-safe**.

---

## INPUT_* Directories (Install-time Context)

```
INPUT_MODS_DIR
INPUT_PLUGINS_DIR
INPUT_DATAPACKS_DIR
INPUT_RESOURCEPACKS_DIR
INPUT_CONFIG_DIR
```

### Behavior

- Used as install-time content sources
- Content is copied or synced once
- Input directories are not watched at runtime

Mounting these directories implies **install-time intent**.

---

## Summary: Install-time Variable Rules

- Applied only once
- Define world structure and rules
- Never re-applied implicitly
- Require explicit world reset to change

If you feel the need to change these:
👉 **Reset the world intentionally**

---

## Next Pages

- Runtime-safe Variables  
- Advanced / Experimental Variables  
- World Reset Mechanism

