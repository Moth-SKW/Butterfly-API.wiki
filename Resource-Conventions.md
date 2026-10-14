# Resource Conventions

Butterfly API uses normal Minecraft and Fabric data/resource packs. Most helper methods register code objects; they do **not** create models, textures, audio files, language entries, or recipes automatically.

## Blocks and items

```text
assets/<modid>/blockstates/<block_id>.json
assets/<modid>/models/block/<block_id>.json
assets/<modid>/textures/block/<block_id>.png
assets/<modid>/items/<item_id>.json
assets/<modid>/models/item/<item_id>.json
```

Custom block loot tables use `data/<modid>/loot_table/blocks/<id>.json`. Recipe data uses `data/<modid>/recipe/<id>.json` on the currently documented targets; verify format requirements for your specific Minecraft version.

## Language

```text
assets/<modid>/lang/en_us.json
```

Creative-tab title keys default to `itemGroup.<modid>.<path>` in the Butterfly tab helpers.

## Sounds

```text
assets/<modid>/sounds.json
assets/<modid>/sounds/<sound_path>.ogg
```

`MOD.sound("name")` registers the event; the actual sound reference and `.ogg` need to exist.

## Plushes

Plushes use standard block/item files plus a honk sound (default `<plush_path>_honk`). See [[Plush Resources]] and [[Plush API]].

## Definition-driven particles

```text
assets/<modid>/butterfly_particles/<path>.json
```

Each definition is addressed by `<modid>:<path>`. A resource such as `assets/example_mod/butterfly_particles/magic/spark.json` is `example_mod:magic/spark`. See [[Particle API]] for the complete JSON schema and runtime requirements.

## Fonts

```text
assets/<modid>/font/<font_id>.json
```

`Texts.registerFont(...)` and `MOD.font(...)` do not write resources for you. Define the normal Minecraft font providers in your data/resource pack. See [[Text Effects and Fonts]].

## Data-driven registry content

```text
data/<modid>/enchantment/<id>.json
data/<modid>/painting_variant/<id>.json
```

These replace attempts to directly register those dynamic registry types using a static `Registrar` helper.

## Multi-version resources

Some resource-pack metadata and rendering formats vary between targets. A separately built Butterfly JAR carries target-specific resource processing; your own mod should likewise ship resources compatible with the Minecraft version it targets. See [[Supported Versions]].

## Related Pages

- [[Registration]]
- [[Blocks and Multiblocks]]
- [[Items]]
- [[Plush Resources]]
- [[Particle API]]
- [[Text Effects and Fonts]]
