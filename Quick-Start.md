# Quick Start

This example assumes you have already installed a Butterfly API build for your Minecraft target (see [[Installation]]) and that your project uses **official Mojang mappings**.

## Create a `ModContext`

In your main Fabric mod initializer:

```java
package com.example;

import moth.butterflyapi.ButterflyApi;
import moth.butterflyapi.mod.ModContext;
import net.fabricmc.api.ModInitializer;
import net.minecraft.world.item.Item;

public final class ExampleMod implements ModInitializer {
    public static final ModContext MOD =
            ButterflyApi.mod("example_mod", "Example Mod");

    @Override
    public void onInitialize() {
        ModItems.init();
    }
}
```

`example_mod` must match your `fabric.mod.json` ID and asset namespace. Normally keep one context and share it throughout the mod.

## Register an item

```java
package com.example;

import net.minecraft.world.item.Item;

public final class ModItems {
    public static final Item WIDGET = ExampleMod.MOD.item("widget", Item::new);

    private ModItems() {}

    public static void init() {}
}
```

`ModItems.init()` makes sure the class is initialized during your common mod entrypoint. The item is registered under `example_mod:widget`; keyed item properties are supplied before construction.

You can also use the item facade:

```java
Item another = ExampleMod.MOD.items().create("another", Item::new);
```

Keep registration in a place that only executes once during the correct startup phase; registering duplicate IDs fails.

## Namespaced IDs and settings

```java
var id = ExampleMod.MOD.id("widget");
var itemProperties = ExampleMod.MOD.itemSettings("widget");
var blockProperties = ExampleMod.MOD.blockSettings("display_case");
```

These are particularly useful when using custom constructors or low-level registration. Ordinary factory methods already supply keyed settings.

## Client initialization

Put renderer, screen, and particle-factory registration in a separate client initializer:

```java
package com.example;

import net.fabricmc.api.ClientModInitializer;

public final class ExampleModClient implements ClientModInitializer {
    @Override
    public void onInitializeClient() {
        var client = ExampleMod.MOD.client();
    }
}
```

Declare this class in the `client` entrypoints of `fabric.mod.json`. **Never call `MOD.client()` from a physical dedicated server.**

## What's next?

- [[Mod Context]] — further helpers
- [[Items]] — item builder, modifiers, and progress bars
- [[Registration]] — registry shortcuts
- [[Text API]], [[Particle API]], [[Outline API]] — specialized features
