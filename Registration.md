# Registration

The `ModContext` helper registers most common static Minecraft content using your mod namespace and correct registry keys. Examples use **official Mojang mappings**.

## Items

```java
import net.minecraft.world.item.Item;

public static final Item SILK_SCRAP = MOD.item(
        "silk_scrap",
        properties -> new Item(properties.stacksTo(64))
);
```

Or:

```java
Item silkScrap = MOD.items().create("silk_scrap", Item::new);
```

Choose one route per ID; both register through the same underlying context. For item progress bars, see [[Items]].

## Blocks

```java
import net.minecraft.world.level.block.Block;
import net.minecraft.world.level.block.SoundType;

public static final Block POLISHED_SILK = MOD.block(
        "polished_silk",
        properties -> new Block(properties
                .strength(1.5F, 3.0F)
                .sound(SoundType.WOOL))
);
```

`MOD.block(...)` creates the matching block item. `MOD.blockOnly(...)` registers a block without an item. More configuration, custom block items, and multiblocks are covered in [[Blocks and Multiblocks]].

## Sounds

```java
import net.minecraft.sounds.SoundEvent;

SoundEvent chime = MOD.sound("silk_chime");
```

The registration does not provide audio files automatically. Add your `assets/<modid>/sounds.json` and referenced `.ogg` resources.

## Additional static registration shortcuts

- `MOD.entity(path, entityType)`
- `MOD.blockEntityType(path, blockEntityType)`
- `MOD.screenHandler(path, menuType)`
- `MOD.statusEffect(path, effect)`
- `MOD.potion(path, potion)`
- `MOD.recipeSerializer(path, serializer)`
- `MOD.recipeType(path, recipeType)`
- `MOD.particle(path, nativeParticleType)`

These overloads expect the Minecraft objects/types appropriate for the selected version. For client-side native particle factories, see [[Client Registration]].

## Data-driven registries

**Enchantments and painting variants** are data-driven in the current supported Minecraft versions. Provide their resource/data definitions under:

```text
data/<modid>/enchantment/<id>.json
data/<modid>/painting_variant/<id>.json
```

The low-level `Registrar.enchantment(...)` and `Registrar.painting(...)` paths intentionally reject direct registration with an explanatory exception.

## Important distinctions

- `MOD.particle(...)` registers a native Minecraft particle type; it is **not** the definition-driven [[Particle API]].
- Registration helpers are not a substitute for resource files, translations, recipes, or loot tables.
- Do not register the same identifier twice.

## Related Pages

- [[Mod Context]]
- [[Items]]
- [[Blocks and Multiblocks]]
- [[Client Registration]]
- [[Resource Conventions]]
