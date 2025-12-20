# FAQ – Differences, Pitfalls, and Common Questions

This page answers common questions and documents **frequent mistakes** seen in real-world operation.

It also explains how this image differs from more traditional Minecraft server images
(such as itzg/minecraft-server) without framing those projects as “wrong”.

---

## Q. How is this different from itzg/minecraft-server?

### Short answer

This image prioritizes **world stability over convenience**.

---

### Design Differences

itzg/minecraft-server is designed for:
- simplicity
- fast setup
- frequent reconfiguration

This image is designed for:
- persistent volumes
- Kubernetes
- modded servers
- long-lived worlds

---

### Key Architectural Difference

**itzg approach (simplified):**
- startup script applies configuration every time
- environment variables are mostly runtime-driven
- restarts are assumed to be safe

**this image:**
- strict install / runtime separation
- world-affecting logic runs once
- restarts are assumed to be frequent and meaningless

Neither approach is universally “better”.
They solve different problems.

---

## Q. Why not just re-run install logic on every restart?

Because **Minecraft worlds are not idempotent**.

In modded environments:
- generation rules are order-dependent
- data packs modify registries
- mods may assume first-load state

Re-running install logic causes:
- subtle corruption
- delayed failures
- unreproducible bugs

The cost of convenience is hidden instability.

---

## Q. Why are world resets so manual?

Because **automatic destruction is dangerous**.

A world reset:
- deletes user data
- cannot be undone
- may affect weeks or months of progress

Requiring a flag file ensures resets are:
- explicit
- auditable
- intentional

If resetting feels inconvenient, that is by design.

---

## Q. I changed env variables but nothing happened. Is this a bug?

Probably not.

If the variable is:
- install-time
- world-affecting

then it is **intentionally ignored** after first startup.

To apply such changes, you must:
- request a world reset
- accept that the world will be recreated

Silent mutation is worse than no effect.

---

## Q. Can I add or remove mods without resetting the world?

Technically: sometimes.  
Operationally: **do not rely on it**.

Even mods that claim to be “runtime-safe” may:
- alter registries
- inject worldgen hooks
- assume first-load behavior

The supported and safe approach is:
- treat mods as immutable per world
- reset intentionally when changing them

---

## Q. Why are resource packs install-time?

Resource packs themselves do not affect world generation,
but their setup modifies server configuration:

- SHA1 calculation
- server.properties mutation
- client enforcement flags

Applying these changes implicitly at runtime creates:
- inconsistent client behavior
- hard-to-debug connection issues

Install once, update deliberately.

---

## Q. My server worked for days and then chunks broke. Why?

This is the most common failure mode.

Typical causes:
- install-time logic re-applied on restart
- datapacks synced after world creation
- mod list changed without reset
- partial config drift

The failure is delayed because:
- corrupted chunks are generated gradually
- symptoms appear far from the cause

This design exists to prevent exactly this.

---

## Q. Is this image overkill for small servers?

Yes — and that is okay.

If you:
- frequently regenerate worlds
- run short-lived servers
- prefer maximum flexibility

Then a simpler image may be better.

This image is for people who say:
“I never want to lose this world.”

---

## Q. Why not support multiple servers sharing one volume?

Because Minecraft is not designed for it.

Multiple writers cause:
- race conditions
- file corruption
- undefined behavior

Horizontal scaling is achieved via:
- orchestration
- restartability
- isolation

Not shared state.

---

## Q. Why are some variables ignored even though they are set?

Because **intent matters more than value**.

Variables are classified by lifecycle.
If a variable does not belong to the current phase,
it is ignored by design.

This avoids:
- accidental world mutation
- operator confusion
- non-deterministic behavior

---

## Q. How do I know what is safe to change?

Follow this rule:

- If it affects **how the server runs** → runtime-safe  
- If it affects **what the world is** → install-time  

When in doubt:
- assume it is not safe
- read the lifecycle documentation
- reset explicitly if necessary

---

## Final Advice

This image assumes:
- you value data over convenience
- you expect restarts
- you operate in automated environments

If that matches your mindset, this design will feel natural.

If not, it may feel restrictive.

Both reactions are valid.

---

## Related Pages

- Lifecycle Design – Install Phase / Runtime Phase  
- Environment Variables – Overview  
- World Reset Mechanism  
- Storage & Persistence

