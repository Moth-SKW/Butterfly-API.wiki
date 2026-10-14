# Supported Versions

Butterfly API 1.4.0 provides separate Fabric mod JARs for each supported Minecraft version. It does **not** select Minecraft versions at runtime: choose the build matching your game or development environment.

## Version matrix

| Minecraft | Java | Minecraft names in source/build | Distribution build |
| --- | --- | --- | --- |
| 1.21.1 | 21 | Official Mojang mappings | Remapped JAR |
| 1.21.11 | 21 | Official Mojang mappings | Remapped JAR |
| 26.1 | 25 | Unobfuscated Minecraft | Direct JAR |
| 26.2 | 25 | Unobfuscated Minecraft | Direct JAR |
| 26.3 | 25 | Unobfuscated Minecraft | Direct JAR |

## Choosing an artifact

For your own mod, use the Butterfly API artifact built for the **same Minecraft version**. For end users, install the matching build and its required Fabric dependencies.

In the source repository, each Minecraft target is a Stonecutter project. Build commands for Windows:

```powershell
.\gradlew.bat :1.21.1:buildAndCollect
.\gradlew.bat :1.21.11:buildAndCollect
.\gradlew.bat :26.1:buildAndCollect
.\gradlew.bat :26.2:buildAndCollect
.\gradlew.bat :26.3:buildAndCollect
```

Collected binaries are placed under `build/libs/<minecraft-version>/`. These commands are for developers building Butterfly API from source.

## Mappings and imports

Examples in this wiki use **official Mojang names**. For instance:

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

## Testing across versions

When developing a mod for multiple Minecraft versions, test its creative tabs, text, outlines, progress bars, plushes, and particles in-game on each target.

## Related Pages

- [[Installation]]
- [[Quick Start]]
- [[Client Registration]]
- [[Troubleshooting]]
