# Client Registration

Use `ModContext.client()` or its shortcut methods to register physical-client features such as renderers, handled screens, model layers, and native particle factories. **Call these from your `ClientModInitializer`, not common initialization.**

```java
import net.fabricmc.api.ClientModInitializer;

public final class ExampleModClient implements ClientModInitializer {
    @Override
    public void onInitializeClient() {
        var client = ExampleMod.MOD.client();
        // Register your client renderers, model layers, and screens here.
    }
}
```

`MOD.client()` throws `IllegalStateException` on a dedicated server.

## Native client registration shortcuts

| `ModContext` shortcut | Equivalent `ClientRegistrar` method | Purpose |
| --- | --- | --- |
| `MOD.entityRenderer(type, factory)` | `MOD.client().entity(type, factory)` | Entity renderer |
| `MOD.blockEntityRenderer(type, factory)` | `MOD.client().blockEntity(type, factory)` | Block-entity renderer |
| `MOD.screen(menuType, provider)` | `MOD.client().screen(menuType, provider)` | Handled screen |
| `MOD.modelLayer(layer, provider)` | `MOD.client().modelLayer(layer, provider)` | Textured model layer |
| `MOD.particleFactory(type, factory)` | `MOD.client().particle(type, factory)` | Native particle factory |

Example:

```java
MOD.entityRenderer(EXAMPLE_ENTITY_TYPE, ExampleEntityRenderer::new);
MOD.particleFactory(EXAMPLE_PARTICLE_TYPE, ExampleParticle.Factory::new);
```

The example types and classes must be defined by your mod. The exact Minecraft/Fabric factory interfaces may change across targets, especially block-entity renderer contracts.

## Block render layers

```java
MOD.cutout(EXAMPLE_BLOCK);
MOD.cutoutMipped(LEAF_BLOCK);
MOD.translucent(GLASS_BLOCK);
```

**Version-dependent behavior:**

- On 1.21.1, the methods register the corresponding legacy layer (including a separate cutout-mipped layer).
- On 1.21.11, `cutout` and `cutoutMipped` both register `ChunkSectionLayer.CUTOUT`; `translucent` registers the translucent layer.
- On 26.1 and newer, these compatibility methods are **no-ops**. Use the modern version's normal resources/material rendering behavior instead.

## Butterfly's JSON particles are separate

`MOD.particleFactory(...)` is for **native particle types**. The JSON-driven emitter system uses [[Particle API]] and `ClientParticles.spawn(...)`; there is no native factory registration required for a definition-driven emitter.

## Troubleshooting

If client registration crashes on a dedicated server, move it to your `ClientModInitializer`, separate the client-only class from common code, and check the `fabric.mod.json` entrypoint declarations.

## Related Pages

- [[Mod Context]]
- [[Particle API]]
- [[Supported Versions]]
- [[Troubleshooting]]
