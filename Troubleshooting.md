# Troubleshooting

## A dependency cannot be resolved

1. Confirm the Butterfly build is **published**, not just present in a local source tree.
2. Check the exact published Maven version and that `https://api.modrinth.com/maven` is in `repositories`.
3. Select a build targeting the same Minecraft version as your mod.
4. Check Java 21 for Minecraft 1.21.x or Java 25 for 26.1–26.3 in the supplied source matrix.

See [[Installation]] and [[Supported Versions]].

## Old wiki imports do not compile

The current source uses official Mojang names. For example, use `net.minecraft.world.item.Item`, `net.minecraft.world.level.block.Block`, `net.minecraft.network.chat.Component`, `net.minecraft.world.phys.Vec3`, and `net.minecraft.world.phys.AABB` in an official-mappings environment. Yarn-mapped projects must translate Minecraft names.

## An item/block crashes during construction

Use `MOD.item(path, factory)` / `MOD.block(path, factory)` or keyed `MOD.itemSettings(path)` / `MOD.blockSettings(path)`. The item/block must have its registry key in settings before construction. Avoid registering the same identifier twice.

## A renderer or outline crashes on a dedicated server

Client-only APIs include `MOD.client()`, `ClientTexts`, `ClientParticles`, `ExpandableTooltips`, `TooltipActions`, `ClientOutlines`, and `ClientItemOutlines`. Use them only from a physical-client initializer or client code, and keep their imports isolated from code loaded on the dedicated server.

## My render-layer method does nothing on 26.x

The `cutout`, `cutoutMipped`, and `translucent` compatibility helpers deliberately have no registration side effect on **26.1 and newer**. See [[Client Registration]] for their per-version behavior.

## A definition-driven particle is not visible

- Confirm its resource lives at `assets/<namespace>/butterfly_particles/<path>.json`.
- Call `ClientParticles.isDefined(id)` after resource reload.
- Check client logs for strict JSON parse errors; unknown fields and invalid values are rejected.
- Confirm `ClientParticles.spawn` runs on the **client main thread** and returned `true`.
- Check the texture exists in the particle atlas and the client isn't at its emitter/particle limits.
- If the trigger is a server event, send a packet yourself: the API does not synchronize particles automatically.

See [[Particle API]].

## Text effects are not showing

- Make sure you build/render a `Component` with the expected Butterfly render style.
- Verify the actual client UI uses the appropriate Minecraft text-rendering path.
- Confirm any custom font has corresponding resource files.
- Test the effect in the Minecraft version being shipped; rendering internals differ across versions.

See [[Text API]], [[Text Effects and Fonts]], and [[Expandable Tooltips]].

## An expandable tooltip never opens

Call `ExpandableTooltips.add(...)` while building the client tooltip list, not only once during item registration. Confirm the selected `TooltipExpandKey` maps to an actual input and that your tooltip callback executes when the tooltip is displayed.

## An item outline is missing

Client item rules apply by `Item` and `ItemOutlineTarget`. Ensure you selected the correct target (`MAIN_HAND`, `OFF_HAND`, `DROPPED`, or `GUI`) and configured it on the physical client. For server-directed held-item outlines, verify the holder currently holds the expected item; the helper clears the viewer's outline otherwise.

See [[Item Outlines]] and [[Entity Outline Parts]].

## Block-position outlines reject a style

Position wireframes are restricted **one-block geometry**, not full model outlines. Avoid black borders, through-wall visibility, model-layer matching, or other unsupported style effects. Start with `ClientOutlines.set(position, "#FFAA00")`.

See [[Client Outlines]].

## A plush has no model or honk

Check the registered ID against all its asset paths. The default honk sound is `<modid>:<plush_path>_honk`; a customized `.sound(...)` needs matching audio resource definitions. Check `sounds.json`, blockstates, models, textures, and item definition files.

See [[Plush API]] and [[Plush Resources]].

## A feature builds but fails visually

A compile or successful client/server startup does not guarantee complete gameplay-level validation. Test creative inventory layouts, font/text effects, outline passes, progress bars, plush animations, multiblocks, and actual particle spawning for each target version.
