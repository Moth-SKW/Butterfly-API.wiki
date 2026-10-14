# Installation

Butterfly API is a Fabric modding library. Select a published Butterfly build that **matches your Minecraft version**. The current source targets Minecraft `1.21.1`, `1.21.11`, `26.1`, `26.2`, and `26.3`, though the existence of a source target does not by itself confirm a public release. See [[Supported Versions]].

## Requirements

| Minecraft | Java |
| --- | --- |
| 1.21.1, 1.21.11 | 21 |
| 26.1, 26.2, 26.3 | 25 |

Fabric Loader and Fabric API must match your game version and the selected Butterfly release. Exact pinned development dependencies are maintained per target in the source project's `stonecutter.properties.toml`.

## Using Modrinth Maven (Groovy `build.gradle`)

When the desired Butterfly version has been published to Modrinth Maven, add:

```gradle
repositories {
    maven {
        url = uri("https://api.modrinth.com/maven")
    }
}

dependencies {
    modImplementation "maven.modrinth:butterfly-api:<published-version>"
}
```

Replace `<published-version>` with the **exact version identifier available from the published Modrinth Maven artifact**. Do not assume the unpublished 4.0.0 build exists yet, or that a development JAR is already on Modrinth.

## Declare the dependency

Your mod's `fabric.mod.json` should include Butterfly's mod ID:

```json
{
  "depends": {
    "butterfly_api": ">=<minimum-published-version>"
  }
}
```

Add this entry **inside your existing `depends` object**, preserving your other game, loader, and Fabric dependencies. Choose the minimum version you actually require. If you need a specific Minecraft-only variant, distribute/test against the matching game version; a dependency range does not make a JAR cross-version compatible.

## Testing an unpublished local build

From the Butterfly API source project, build the target you need:

```powershell
.\gradlew.bat :1.21.11:buildAndCollect
```

Use the matching version's output from `build/libs/1.21.11/`. For development, either add the built JAR through your project's standard local dependency arrangement or publish an appropriate Maven artifact locally if your build is configured for that. Do not assume a future version's Modrinth coordinate already resolves.

## Names and imports

The examples in these updated wiki pages use **official Mojang mappings** (`net.minecraft.world.item.Item`, etc.). If your mod uses Yarn mappings, translate the Minecraft class and method names while retaining Butterfly's `moth.butterflyapi` imports.

## Next

- [[Quick Start]]
- [[Mod Context]]
- [[Supported Versions]]
