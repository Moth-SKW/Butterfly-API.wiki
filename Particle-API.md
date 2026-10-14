# Particle API

Butterfly API supports **definition-driven client particle emitters** described by JSON and spawned with `ClientParticles`. This system is independent of native `ParticleType` registration and does **not** automatically send packets or synchronize effects from server to client.

## Create a definition

Save the following file:

```text
assets/example_mod/butterfly_particles/magic/spark.json
```

The definition identifier is `example_mod:magic/spark`:

```json
{
  "format_version": 1,
  "emitter": {
    "lifetime": [0.75, 1.25],
    "emission_rate": 16,
    "shape": { "type": "sphere", "radius": 0.2 }
  },
  "particle": {
    "lifetime": [0.4, 0.8],
    "position": [0, 0, 0],
    "velocity": [0, 0.04, 0],
    "acceleration": [0, -0.001, 0],
    "color": { "start": "#FFD26AFF", "end": "#FF5A00" },
    "size": { "start": 0.12, "end": 0.02 },
    "texture": "minecraft:particle/dust"
  }
}
```

The `texture` value is a particle-atlas sprite identifier. If omitted it defaults to `minecraft:particle/dust`. Custom sprites must be added to the Minecraft particle atlas using normal resource conventions; Butterfly does not construct a dynamic atlas.

## Spawn on the client

Call from client-side game code on the client's main thread:

```java
import moth.butterflyapi.client.particle.ClientParticles;

boolean started = ClientParticles.spawn(
        MOD.id("magic/spark"),
        x, y, z
);
```

The overload accepting `Vec3` is also available. `spawn` returns `false` if the ID is undefined, the emitter limit has been reached, or the call context is invalid.

Useful checks:

```java
boolean known = ClientParticles.isDefined(MOD.id("magic/spark"));
int emitters = ClientParticles.activeEmitterCount();
int particles = ClientParticles.activeParticleCount();
ClientParticles.clear();
```

Use your own network message if a server event needs to start the effect on a remote client; receiving the message should enqueue the client-side spawn safely.

## Fields and limits

| Field | Accepted values |
| --- | --- |
| `format_version` | `1` |
| `emitter.lifetime` | Number or `[min, max]` in seconds, between 0 and 600 |
| `emitter.emission_rate` | 0–1024 particles per second |
| `emitter.shape` | `"point"` (default), `{ "type": "box", "half_extent": [x,y,z] }`, or `{ "type": "sphere", "radius": n }` |
| `particle.lifetime` | Number or `[min, max]`, 0.05–60 seconds |
| `particle.position`, `velocity`, `acceleration` | Three-number arrays |
| `particle.color` | Hex `#RRGGBB` / `#RRGGBBAA`, or `{ "start": ..., "end": ... }` |
| `particle.size` | Number, `[min, max]`, or `{ "start": ..., "end": ... }`; permitted sizes 0.01–16 |
| `particle.texture` | Optional particle-atlas sprite identifier |

The loader rejects unsupported fields, invalid colors, malformed ranges, unknown shapes, and non-finite values. Check the logs when a definition is not available.

## Performance safeguards

The implementation caps active emitters at **128**, live particles at **8192**, and spawn work at **256 particles per emitter per tick**. Work over budget is discarded instead of accumulated. These are fixed safety limits, not performance guarantees.

Definitions are loaded as client resources; resource reload replaces the active definition set. Emitters and particles clear on resource reload, world changes, and disconnect.

Bundled sample resource identifiers in the source are `butterfly_api:examples/ember`, `butterfly_api:examples/cloud`, and `butterfly_api:examples/burst`.

## Native particles vs Butterfly emitters

Use `MOD.particle(...)` plus `MOD.particleFactory(...)` for native Minecraft `ParticleType` registration. Use `ClientParticles.spawn(...)` for a JSON-defined client emitter. Registering one does not register the other.

## Related Pages

- [[Client Registration]]
- [[Resource Conventions]]
- [[Supported Versions]]
- [[Troubleshooting]]
