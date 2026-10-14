# Client Outlines

`ClientOutlines` provides **local-only** outlines for entity and block-entity renderers, plus unit-block wireframes at `BlockPos` positions. These must be called from client code.

## Local entity outlines

```java
import moth.butterflyapi.client.outline.ClientOutlines;
import moth.butterflyapi.outline.OutlineStyle;

ClientOutlines.set(targetEntity, OutlineStyle.of("#FFAA33"));
ClientOutlines.clear(targetEntity);
```

For individually styled parts:

```java
import moth.butterflyapi.outline.EntityOutlinePart;

ClientOutlines.setPart(targetEntity, EntityOutlinePart.MAIN_HAND, OutlineStyle.of("#00FFAA"));
ClientOutlines.clearPart(targetEntity, EntityOutlinePart.MAIN_HAND);
```

`setArmor`, `clearArmor`, `setHeldItems`, and `set(entity, EntityOutline)` are also available. See [[Entity Outline Parts]].

## Local block-entity outlines

```java
ClientOutlines.set(blockEntity, OutlineStyle.of("#FFD166"));
ClientOutlines.clear(blockEntity);
```

## Block-position wireframes

```java
import net.minecraft.core.BlockPos;

BlockPos marker = new BlockPos(10, 64, 10);
ClientOutlines.set(marker, "#FF8800");
ClientOutlines.clear(marker);
```

For several positions:

```java
ClientOutlines.setAll(positions, "#66CCFF");
```

**Unlike model outlines**, position outlines display simple unit-block wireframes. The string and builder overloads start with a one-pixel, wall-occluded style. These wireframes reject unsupported effects such as black borders, through-wall display, model-layer matching, or incompatible geometry settings. Supplying an unsupported `OutlineStyle` will not upgrade them into model outlines.

Use `ClientOutlines.get(position)` to read a local position style.

## Read/clear local state

```java
var local = ClientOutlines.getLocal(targetEntity);
var effective = ClientOutlines.getEffective(targetEntity);
var composed = ClientOutlines.getEffectiveOutline(targetEntity);

ClientOutlines.clearAll();
```

`getEffective` includes currently applicable server state where relevant, while `getLocal` reports locally configured state.

## Client item highlights

Use `ClientItemOutlines.set(...)` to attach rules to an `Item` for main hand, off hand, dropped entity, or GUI contexts. See [[Item Outlines]].

## Related Pages

- [[Outline API]]
- [[Outline Styles]]
- [[Server Outlines]]
- [[Entity Outline Parts]]
- [[Item Outlines]]
