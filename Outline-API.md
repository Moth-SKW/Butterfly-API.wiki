# Outline API

Butterfly API can display configurable outlines on entities and block entities, with both server-synchronized and client-local control. Additional APIs support per-part entity outlines, held/dropped/GUI item outlines, and client-only block-position wireframes.

## Create a style

```java
import moth.butterflyapi.outline.OutlineStyle;
import moth.butterflyapi.outline.OutlinePlacement;

OutlineStyle style = OutlineStyle.builder("#66CCFF")
        .thickness(2)
        .placement(OutlinePlacement.CENTERED)
        .visibleThroughWalls(true)
        .blackBorder(false)
        .consistentThickness(true)
        .build();
```

For full style settings and limits, see [[Outline Styles]].

## Combined entity outline

```java
import moth.butterflyapi.outline.ServerOutlines;

ServerOutlines.set(entity, style);
ServerOutlines.clear(entity);
```

This shorthand outlines the combined rendered silhouette. To style body, armor slots, hands, and features separately, see [[Entity Outline Parts]].

## Show only one viewer

```java
ServerOutlines.setFor(viewer, entity, style);
ServerOutlines.clearFor(viewer, entity);
```

The `viewer` must be the appropriate `ServerPlayer`. Server APIs also accept block entities.

## Local client outlines

```java
import moth.butterflyapi.client.outline.ClientOutlines;

ClientOutlines.set(entity, style);
ClientOutlines.clear(entity);
```

These affect only the current client. The client-only API can also outline `BlockPos` positions, but these are **unit-block wireframes** and have a restricted supported style set. See [[Client Outlines]].

## Item outlines

For a client-local item-type rule:

```java
import moth.butterflyapi.client.outline.ClientItemOutlines;
import moth.butterflyapi.outline.ItemOutlineTarget;

ClientItemOutlines.set(myItem, style, ItemOutlineTarget.GUI, ItemOutlineTarget.DROPPED);
```

For server-directed item outlines visible to a specific viewer, use `ServerItemOutlines`. See [[Item Outlines]].

## Choose the appropriate API

| Need | API |
| --- | --- |
| Server-synced entity/block-entity outlines | [[Server Outlines]] |
| Local entity/block-entity and `BlockPos` outlines | [[Client Outlines]] |
| Different body, armor, hand, and feature colors | [[Entity Outline Parts]] |
| Held, dropped, and GUI item highlights | [[Item Outlines]] |
| Thickness, wall visibility, placement, borders | [[Outline Styles]] |

## Notes

Outline rendering may vary with renderer architecture and Minecraft target; test visually. Call the client-only APIs solely on the physical client. Outline style data does not automatically implement equipment-change tracking or an item-type rule on the server.
