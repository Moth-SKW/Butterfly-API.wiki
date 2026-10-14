# Plush API

Butterfly API creates reusable, interactive plush blocks using **standard Minecraft block models**; GeckoLib is not required. A registered plush includes its block, matching item, shared block entity support, honk sound, and squish interaction.

## Register plush definitions

Implement `PlushEntrypoint`:

```java
import moth.butterflyapi.plush.PlushEntrypoint;
import moth.butterflyapi.plush.PlushRegistrar;

public final class ExamplePlushes implements PlushEntrypoint {
    @Override
    public void registerPlushes(PlushRegistrar registrar) {
        registrar.plush(ExampleMod.MOD, "glow_moth_plush");
    }
}
```

Declare it in the `entrypoints` section of `fabric.mod.json`:

```json
{
  "entrypoints": {
    "butterfly_api:plush": ["com.example.ExamplePlushes"]
  }
}
```

Merge this into your existing JSON rather than replacing other entrypoints. Butterfly collects the definitions and registers them during its plush bootstrap.

## Customize sound and interaction

```java
registrar.plush(ExampleMod.MOD, "glow_moth_plush", plush -> plush
        .sound("glow_moth_plush_honk")
        .soundVolume(0.8F)
        .soundPitch(0.9F, 1.1F)
        .soundCooldownTicks(10)
        .onUse(blockEntity -> blockEntity.setChanged())
);
```

- `.sound(String)` changes the sound identifier in the mod's namespace.
- `.soundVolume(float)` accepts values from **0.0 to 4.0**.
- `.soundPitch(float)` sets a constant pitch; `.soundPitch(min, max)` selects a range. Both values must be from **0.5 to 2.0**, with `min <= max`.
- `.soundCooldownTicks(int)` must be nonnegative; `0` is the default.
- `.onUse(...)` runs your optional custom use behavior.

Default settings are volume `1.0`, pitch `1.0`, and **no sound cooldown**, preserving the previous behavior unless you opt in.

You can also configure `.blockSettings(...)` and `.itemSettings(...)` through the builder. For low-level usage, `MOD.plush("id")` provides a `PlushDefinition.Builder`.

## Resource checklist

```text
assets/<modid>/blockstates/<plush>.json
assets/<modid>/models/block/<plush>.json
assets/<modid>/models/item/<plush>.json
assets/<modid>/items/<plush>.json
assets/<modid>/textures/block/<plush>.png
assets/<modid>/sounds.json
assets/<modid>/sounds/<plush>_honk.ogg

data/<modid>/loot_table/blocks/<plush>.json
```

The default sound ID is `<modid>:<plush>_honk`. Custom sound paths require matching sound declarations and audio resources. See [[Plush Resources]] for the complete asset setup.

Registered plush blocks and items participate in the shared tags exposed by `ButterflyApiTags`. See [[Shared Tags]].

## Related Pages

- [[Plush Resources]]
- [[Shared Tags]]
- [[Resource Conventions]]
- [[Troubleshooting]]
