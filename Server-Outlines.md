# Server Outlines

`ServerOutlines` controls entity and block-entity highlights from the **logical server** and supports per-viewer overrides. Styling code shown here uses the `moth.butterflyapi.outline` package.

## Set and clear a global entity outline

```java
import moth.butterflyapi.outline.ServerOutlines;
import moth.butterflyapi.outline.OutlineStyle;

OutlineStyle quest = OutlineStyle.of("#66CCFF");
ServerOutlines.set(targetEntity, quest);
ServerOutlines.clear(targetEntity);
```

## Viewer-specific outlines

```java
ServerOutlines.setFor(viewer, targetEntity, quest);
ServerOutlines.clearFor(viewer, targetEntity);
```

Use this when different players should see different outlines for the same entity.

## Per-part entity outlines

```java
import moth.butterflyapi.outline.EntityOutlinePart;

ServerOutlines.setPart(targetEntity, EntityOutlinePart.MAIN_HAND, quest);
ServerOutlines.setPartFor(viewer, targetEntity, EntityOutlinePart.BODY, quest);
ServerOutlines.clearPartFor(viewer, targetEntity, EntityOutlinePart.BODY);
```

For the full builder and armor helpers, see [[Entity Outline Parts]]. `ServerOutlines.getOutline(entity)` and `getOutlineFor(viewer, entity)` retrieve the stored `EntityOutline` when available.

## Armor highlights

```java
import net.minecraft.world.entity.EquipmentSlot;

ServerOutlines.setArmor(targetEntity, EquipmentSlot.HEAD, quest);

int changed = ServerOutlines.setArmorOnWearers(
        serverLevel,
        myHelmetItem,
        EquipmentSlot.HEAD,
        quest
);
```

The wearer search applies to loaded living entities in that world at the moment of the call; it should run on the logical server thread. It is not automatically updated when equipment changes.

## Block-entity outlines

```java
ServerOutlines.set(myBlockEntity, quest);
ServerOutlines.setFor(viewer, myBlockEntity, quest);
ServerOutlines.clear(myBlockEntity);
ServerOutlines.clearFor(viewer, myBlockEntity);
```

## Server-directed item outlines

Use `ServerItemOutlines` for a specific viewer's held/dropped item outlines, after confirming the entity currently holds or contains the expected item. Details are in [[Item Outlines]].

## Limitations

- `ServerOutlines` has **no `BlockPos` wireframe API**. Use the client-local [[Client Outlines]] helpers for that.
- Server-to-client outline synchronization does not imply persistent storage for arbitrary equipment tracking rules.
- Custom renderers may require in-game testing on each version.

## Related Pages

- [[Outline API]]
- [[Entity Outline Parts]]
- [[Item Outlines]]
- [[Client Outlines]]
