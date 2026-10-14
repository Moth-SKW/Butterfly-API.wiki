# Installation

Butterfly API 1.4.0 is a Fabric modding library supporting Minecraft `1.21.1`, `1.21.11`, `26.1`, `26.2`, and `26.3`. Choose a Butterfly API build that **matches your Minecraft version**. See [[Supported Versions]].

## Requirements

| Minecraft | Java |
| --- | --- |
| 1.21.1, 1.21.11 | 21 |
| 26.1, 26.2, 26.3 | 25 |

Fabric Loader and Fabric API must match your Minecraft version and the Butterfly API build you use.

## Using Modrinth Maven (Groovy `build.gradle`)

Add the Modrinth Maven repository and Butterfly API dependency:

```gradle
repositories {
    maven {
        url = uri("https://api.modrinth.com/maven")
    }
}

dependencies {
    modImplementation "maven.modrinth:butterfly-api:<version>"
}
```

Replace `<version>` with the Modrinth Maven version for the Butterfly API build matching your Minecraft version.

## Declare the dependency

Your mod's `fabric.mod.json` should include Butterfly's mod ID:

```json
{
  "depends": {
    "butterfly_api": ">=1.4.0"
  }
}
```

Add this entry **inside your existing `depends` object**, preserving your other game, loader, and Fabric dependencies. Use the minimum Butterfly API version your mod requires. For Minecraft compatibility, use the matching build; a dependency range does not make a JAR cross-version compatible.

## Local development builds

From the Butterfly API source project, build the target you need:

```powershell
.\gradlew.bat :1.21.11:buildAndCollect
```

The output is collected under `build/libs/1.21.11/`. For local development, include the generated JAR in your project or publish the corresponding Maven artifact to your local repository.

## Names and imports

The examples in this wiki use **official Mojang mappings** (`net.minecraft.world.item.Item`, etc.). If your mod uses Yarn mappings, translate the Minecraft class and method names while retaining Butterfly's `moth.butterflyapi` imports.

## Next

- [[Quick Start]]
- [[Mod Context]]
- [[Supported Versions]]
