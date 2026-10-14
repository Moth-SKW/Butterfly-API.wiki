# Butterfly API

Butterfly API is a developer library for **Fabric mods** that reduces repetitive setup code while staying compatible with normal Minecraft and Fabric systems.

The ongoing 4.0.0 documentation update describes the multi-version API under development. Refer to [[Supported Versions]] for the source targets and release-status caveat; the uploaded source snapshot is currently labeled `1.4.0` in build properties.

## Getting Started

1. [[Supported Versions]] — pick a Minecraft target and Java version.
2. [[Installation]] — add the matching Butterfly API dependency.
3. [[Quick Start]] — create a `ModContext` and register an item.
4. [[Mod Context]] — identifiers, settings, registries, and client helpers.

## Features

| System | Pages |
| --- | --- |
| Registration and blocks | [[Registration]], [[Blocks and Multiblocks]] |
| Items and item bars | [[Items]] |
| Creative inventory | [[Creative Tabs]], [[Tab Categories and Styling]] |
| Plush blocks | [[Plush API]], [[Plush Resources]] |
| Outlines | [[Outline API]], [[Outline Styles]], [[Entity Outline Parts]], [[Item Outlines]], [[Server Outlines]], [[Client Outlines]] |
| Definition-driven particles | [[Particle API]] |
| Rich and animated text | [[Text API]], [[Text Effects and Fonts]], [[Expandable Tooltips]] |
| Client registration | [[Client Registration]] |
| Utilities | [[Math Utilities]], [[Bootstrap Helpers]], [[Shared Tags]] |
| Files and diagnostics | [[Resource Conventions]], [[Troubleshooting]] |

## Basic example

```java
import moth.butterflyapi.ButterflyApi;
import moth.butterflyapi.mod.ModContext;
import net.minecraft.world.item.Item;

public static final ModContext MOD = ButterflyApi.mod("example_mod", "Example Mod");
public static final Item WIDGET = MOD.item("widget", Item::new);
```

Butterfly API supplies a registration key and keyed item settings. Content and client-only functionality still need to be initialized at the appropriate Fabric entrypoints.

## Documentation conventions

Examples use **official Mojang names**, as in the current source. Imports and native types can differ for Yarn-mapped projects. Particle definitions are client-local and require your own networking for multiplayer triggers.

This is developer documentation, not a replacement for Fabric and Minecraft APIs. The `internal` packages are implementation details, not stable integration targets.
