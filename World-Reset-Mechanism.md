# World Reset Mechanism

This page explains **how world resets work**, **why they are explicit**, and **how to perform them safely**.

World resets are intentionally **not automatic**.

They exist to make destructive actions:
- visible
- intentional
- difficult to trigger by accident

---

## Why World Resets Exist

Some changes fundamentally redefine the world:

- mods
- datapacks
- world generation rules
- server implementation or version

Applying these changes without recreating the world causes:
- terrain corruption
- mismatched dimensions
- silent data loss

Therefore, the only safe way to apply such changes is a **full world reset**.

---

## Design Rule

> A world reset must never happen implicitly.

If a world reset occurs, it should be because:
- a human explicitly requested it
- the consequences were understood
- backups were taken if needed

No environment variable alone can silently reset the world.

---

## How a World Reset Is Triggered

A world reset is triggered **only** when a reset flag is present.

### Reset Flag

```
reset-world.flag
```

This file must exist inside the data directory:

```
/data/reset-world.flag
```

Without this file:
- the install phase is skipped
- the existing world is always preserved

---

## What Happens During a World Reset

When the reset flag is detected:

1. The server does **not** start immediately
2. The existing world data is removed
3. Install phase is executed again
4. A new world is generated
5. The reset flag is deleted

This ensures the reset:
- happens once
- cannot loop
- is clearly visible in logs

---

## What Is Removed

During a reset, the following are removed:

- world directory
- dimension data
- any generated world artifacts

What is **not** removed:
- logs (unless manually deleted)
- external backups
- unrelated data outside the world directory

Exact behavior depends on configuration, but the reset always targets **world data only**.

---

## Safety Guarantees

The reset mechanism guarantees:

- No reset without an explicit flag
- No reset on normal restarts
- No reset caused by env changes
- No reset caused by container replacement

If you did not create the flag, **the world will not reset**.

---

## Kubernetes Considerations

On Kubernetes:
- pods are ephemeral
- volumes are persistent
- restarts are frequent

This mechanism ensures:
- pod rescheduling does not reset the world
- image upgrades do not reset the world
- configuration changes do not reset the world

Only a deliberate action touching the PVC can reset the world.

---

## How to Perform a World Reset (Step by Step)

### 1. Stop the server

Ensure the server is not running.

---

### 2. Create the reset flag

Example:

```
touch /data/reset-world.flag
```

Or via Kubernetes:

```
kubectl exec -it <pod> -- touch /data/reset-world.flag
```

---

### 3. Start the server

On the next startup:
- the reset is detected
- the world is recreated
- install-time variables are re-applied

---

### 4. Verify and clean up

- Confirm the world is newly generated
- Confirm mods/datapacks match expectations
- The reset flag will be automatically removed

---

## Common Mistakes

❌ Expecting env changes to reset the world  
❌ Forgetting to back up before resetting  
❌ Deleting world files manually while the server is running  

---

## Mental Model

Think of a world reset as:

> Destroying the universe and creating a new one.

It should feel heavy, explicit, and irreversible.

That is intentional.

---

## Related Pages

- Lifecycle Design – Install Phase / Runtime Phase  
- Environment Variables – Install-time Variables  
- Storage & Persistence

