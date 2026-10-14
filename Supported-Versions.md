# Supported Versions

Butterfly API builds separate Fabric mod JARs for each Minecraft target. It does **not** select Minecraft versions at runtime: choose the build matching the version of your game or development environment.

## Version matrix

The current multi-version source tree has the following targets:

| Minecraft | Java | Minecraft names in source/build | Distribution build |
| --- | --- | --- | --- |
| 1.21.1 | 21 | Official Mojang mappings | Remapped JAR |
| 1.21.11 | 21 | Official Mojang mappings | Remapped JAR |
| 26.1 | 25 | Unobfuscated Minecraft | Direct JAR |
| 26.2 | 25 | Unobfuscated Minecraft | Direct JAR |
| 26.3 | 25 | Unobfuscated Minecraft | Direct JAR |

These are **source-tree targets**, not a statement that every corresponding build has been publicly released. Check the published files before choosing a dependency version. Version 4.0.0 is the planned wiki/API update; the supplied development snapshot is still labeled 1.4.0 in its build properties.

## Choosing an artifact

For your own mod, use the Butterfly API artifact built for the **same Minecraft version**. For end users, install the matching build and its required Fabric dependencies.

When working with the current source repository, each target is a Stonecutter project. Examples (Windows):

```powershell
.\gradlew.bat :1.21.1:buildAndCollect
.\gradlew.bat :1.21.11:buildAndCollect
.\gradlew.bat :26.1:buildAndCollect
.\gradlew.bat :26.2:buildAndCollect
.\gradlew.bat :26.3:buildAndCollect
```

Collected binaries are placed under `build/libs/<minecraft-version>/` in the source build. These are **contributor build commands**, not required steps for ordinary Modrinth users.

## Mappings and imports

Examples in this wiki use **official Mojang names**, matching the current source. For instance:

```java
import net.minecraft.world.item.Item;
import net.minecraft.world.level.block.Block;
import net.minecraft.network.chat.Component;
import net.minecraft.world.phys.Vec3;
import net.minecraft.world.phys.AABB;
```

Projects using Yarn names need equivalent mapped imports and method names. Minecraft's 26.x line is unobfuscated; don't copy 1.21.x Yarn snippets into it unchanged.

## Version-sensitive features

- `ModContext` remains the primary helper across targets, but native Minecraft types and rendering contracts can differ.
- `MOD.cutout`, `cutoutMipped`, and `translucent` do explicit block render-layer registration on 1.21.x. On 26.1+ they are compatibility no-ops; use the current Minecraft resource/rendering conventions instead.
- `cutoutMipped` is mapped to `CUTOUT` in the 1.21.11 implementation rather than using a separate mipped layer.
- Some block-entity renderer and GUI APIs differ between targets. Keep client registrations inside your client initializer.
- Definition-driven particle emitters are local client effects and have no automatic server-to-client network synchronization.

## Release compatibility

A successful compile or launch does not prove every rendering feature has been visually tested. Verify creative tabs, text, outlines, progress bars, plushes, and particles in-game for the particular target you plan to support.

## Related Pages

- [[Installation]]
- [[Quick Start]]
- [[Client Registration]]
- [[Troubleshooting]]
