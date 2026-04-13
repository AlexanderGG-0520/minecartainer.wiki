# Recent Runtime Changes

This page tracks runtime behavior that was added or refined after the earlier Wiki pages were first written.

It exists to keep the documentation aligned with the actual implementation.

* * *

## Log timestamp controls

The runtime supports configurable log timestamp behavior.

Environment variables:

* `LOG_TZ`
* `LOG_TS_FORMAT`

Defaults:

* `LOG_TZ=UTC`
* `LOG_TS_FORMAT=iso8601`

This is useful for Kubernetes logs and other operational environments where container logs are treated as a primary debugging surface.

* * *

## Expanded Java runtime targets

The image family now supports multiple Java versions instead of assuming a single mainline runtime.

Current targets include:

* Java 8
* Java 11
* Java 17
* Java 21
* Java 25
* Java 25 GPU runtime

This allows better alignment with real-world server compatibility requirements.

* * *

## Safer `server.properties` bootstrap logic

`server.properties` generation is now handled differently depending on the server type.

Examples:

* vanilla / paper / purpur use `server.jar`
* fabric uses `fabric-server-launch.jar`
* forge / neoforge use `run.sh`
* velocity skips `server.properties`

This avoids pretending every server runtime boots the same way.

* * *

## Velocity installation via Fill v3

Velocity installation now follows PaperMC Fill v3 style resolution.

Behavior includes:

* build selection by time
* channel handling
* fallback when the requested channel is unavailable
* URL extraction from the download object

This is more robust for modern Velocity distribution behavior.

* * *

## Paper / Velocity config automation

Proxy-related config can now be generated or patched from environment variables.

Affected configuration may include:

* `velocity.toml`
* `paper-global.yml`
* `paper.yml`
* `spigot.yml`

This improves consistency in GitOps and container-first deployments.

* * *

## Safer plugin activation policy

Plugin activation is more conservative than a naive full overwrite.

General policy:

* jars are updated intentionally
* non-jar plugin state is protected more carefully
* `.paper-remapped/` is excluded from destructive handling

This is important for long-lived persistent deployments.

* * *

## World reset flag expiry

World reset now includes flag-age validation.

General behavior:

* reset requires an explicit flag file
* stale flags are rejected
* reset requests are consumed once
* optional world backup can be created before deletion

This lowers the chance of accidental destructive resets after failed rollouts or delayed restarts.

* * *

## Direction of the project

The runtime is becoming:

* stricter
* more explicit
* safer around persistence
* more aware of actual server-type differences

It is **not** moving toward a more magical abstraction layer.

That is intentional.