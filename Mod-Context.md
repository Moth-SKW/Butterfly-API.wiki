# Mod Context

`ModContext` is the central helper for identifiers, keyed content settings, registration, client registrars, and reusable facades.

```java
import moth.butterflyapi.ButterflyApi;
import moth.butterflyapi.mod.ModContext;

public static final ModContext MOD = ButterflyApi.mod("example_mod", "Example Mod");
```

`ModContext.of("example_mod", "Example Mod")` is also available.

## Namespace and keys

```java
MOD.id("ruby");              // example_mod:ruby
MOD.itemKey("ruby");
MOD.blockKey("ruby_block");
MOD.itemSettings("ruby");
MOD.blockSettings("ruby_block");
MOD.modId();
MOD.modName();
MOD.logger();
```

Minecraft requires keyed settings for content construction on supported versions; factory-based `MOD.item` and `MOD.block` manage them for you.

## Register common content

```java
Item ruby = MOD.item("ruby", Item::new);
Block rubyBlock = MOD.block("ruby_block", Block::new);
SoundEvent ping = MOD.sound("ping");
```

Other shortcuts cover entities, block entity types, menus (`screenHandler`), status effects, potions, recipe serializers/types, native particle types, `blockOnly`, `door`, and `blockBuilder`. See [[Registration]] and [[Blocks and Multiblocks]]. Enchantments and painting variants are data-driven registries: the corresponding direct `Registrar` methods throw an explanatory exception instead of pretending those can be registered like simple static content.

## Facades

```java
MOD.registrar();
MOD.items();
MOD.blocks();
MOD.tabs();
MOD.itemBuilder("special", Item::new);
MOD.tabBuilder("main");
MOD.plush("moth_plush");
MOD.font("rune");
```

`MOD.items().builder(...)` and `MOD.itemBuilder(...)` access the same item builder; they do not use a separate registry.

## Client helpers

```java
MOD.client();
MOD.cutout(...);
MOD.translucent(...);
MOD.entityRenderer(...);
MOD.blockEntityRenderer(...);
MOD.screen(...);
MOD.modelLayer(...);
MOD.particleFactory(...);
```

Client methods must only be used on the physical client. `MOD.client()` throws on a dedicated server. See [[Client Registration]] for version-dependent render-layer behavior.

## Related Pages

- [[Quick Start]]
- [[Registration]]
- [[Items]]
- [[Creative Tabs]]
- [[Plush API]]
- [[Client Registration]]
