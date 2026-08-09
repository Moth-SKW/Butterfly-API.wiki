# Registration

Butterfly API provides registration helpers through `ModContext` and `Registrar`.

For most normal registrations, you can use the shortcut methods directly on your `ModContext`.

```java
public static final ModContext MOD =
        ButterflyApi.mod("example_mod", "Example Mod");
```

## Items

Register an item with:

```java
public static final Item EXAMPLE_ITEM = MOD.item(
        "example_item",
        settings -> new Item(settings)
);
```

This registers:

```text
example_mod:example_item
```

The factory receives item settings containing the correct 1.21.11 registry key.

## Blocks

Register a block and matching block item with:

```java
public static final Block EXAMPLE_BLOCK = MOD.block(
        "example_block",
        settings -> new Block(settings)
);
```

By default, `block(...)` registers both:

```text
example_mod:example_block
```

as a block and as an item.

## Blocks Without Items

Use `blockOnly(...)` when the block should not receive a matching item.

```java
Block block = new Block(MOD.blockSettings("example_block"));

MOD.blockOnly("example_block", block);
```

## Doors

The `door(...)` helper registers a block with a `TallBlockItem` instead of a normal `BlockItem`.

```java
MOD.door("example_door", EXAMPLE_DOOR);
```

## Block Builder

For more control, use `blockBuilder(...)`.

```java
public static final BlockRegistration<Block> EXAMPLE_BLOCK =
        MOD.blockBuilder("example_block", Block::new)
                .settings(settings -> settings.strength(2.0F))
                .register();
```

The builder uses a normal block item by default.

### Change Item Settings

```java
MOD.blockBuilder("example_block", Block::new)
        .itemSettings(settings -> settings.maxCount(16))
        .register();
```

### No Block Item

```java
MOD.blockBuilder("example_block", Block::new)
        .noItem()
        .register();
```

### Tall Block Item

```java
MOD.blockBuilder("example_door", settings -> new DoorBlock(...))
        .tallBlockItem()
        .register();
```

### Custom Item Factory

```java
MOD.blockBuilder("example_block", Block::new)
        .itemFactory(block -> new CustomBlockItem(
                block,
                MOD.itemSettings("example_block")
        ))
        .register();
```

`register()` returns a `BlockRegistration` containing:

```java
registration.block();
registration.item();
```

The item may be `null` when `.noItem()` is used.

## Sounds

Create and register a normal sound event with:

```java
public static final SoundEvent EXAMPLE_SOUND =
        MOD.sound("example_sound");
```

You can also provide an existing `SoundEvent`:

```java
MOD.sound("example_sound", soundEvent);
```

## Other Registry Helpers

Butterfly API also provides helpers for:

```java
MOD.entity(...)
MOD.blockEntityType(...)
MOD.screenHandler(...)
MOD.statusEffect(...)
MOD.potion(...)
MOD.recipeSerializer(...)
MOD.recipeType(...)
MOD.particle(...)
MOD.tab(...)
```

## Generic Registration

For registries without a dedicated shortcut, use:

```java
MOD.register(registry, "path", value);
```

Butterfly API automatically creates the identifier using your mod namespace.

## Registrar

The underlying registrar can be accessed directly:

```java
MOD.registrar();
```

For normal usage, the shortcut methods on `ModContext` are usually simpler.

## Enchantments and Paintings

Minecraft 1.21.11 handles enchantments and painting variants through data-driven dynamic registries.

Because of this:

```java
MOD.enchantment(...)
MOD.painting(...)
```

do not perform normal static registry registration.

Their actual registry entries should be defined through Minecraft's data-driven systems.

## Related Pages

* [[Mod Context]]
* [[Creative Tabs]]
* [[Client Registration]]
