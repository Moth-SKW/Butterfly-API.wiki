# Item Outlines

Butterfly API can outline specific item types in the **main hand**, **off hand**, **as dropped item entities**, and **in GUI item slots**.

## Client-local item rules

Register a client rule for an `Item`:

```java
import moth.butterflyapi.client.outline.ClientItemOutlines;
import moth.butterflyapi.outline.ItemOutlineTarget;
import moth.butterflyapi.outline.OutlineStyle;

ClientItemOutlines.set(
        EXAMPLE_ITEM,
        OutlineStyle.of("#4CC9F0"),
        ItemOutlineTarget.MAIN_HAND,
        ItemOutlineTarget.DROPPED,
        ItemOutlineTarget.GUI
);
```

These rules are **client-side** and identify the item by type. `ItemOutlineTarget` provides `MAIN_HAND`, `OFF_HAND`, `DROPPED`, and `GUI`. GUI outlines render around the 16-pixel rendered item icon.

Use `ClientItemOutlines.clear(item, target)` to clear one rule, `clear(item)` to remove its rules, or `clearAll()` to remove every local item rule. To look up a rule for an item stack, use `ClientItemOutlines.get(stack, target)`.

## Server-directed held items

`ServerItemOutlines` provides viewer-specific helpers for items held by entities:

```java
import moth.butterflyapi.outline.ServerItemOutlines;

boolean applied = ServerItemOutlines.setHeldFor(
        viewer,
        holder,
        EXAMPLE_ITEM,
        ItemOutlineTarget.MAIN_HAND,
        OutlineStyle.of("#7CFF6B")
);
```

This applies only if the holder **currently holds that item in the specified hand**. Otherwise the corresponding outline component is cleared for the viewer and the method returns `false`.

Find the closest other player automatically:

```java
boolean applied = ServerItemOutlines.setHeldForNearestOther(
        holder,
        EXAMPLE_ITEM,
        ItemOutlineTarget.MAIN_HAND,
        OutlineStyle.of("#7CFF6B")
);
```

The nearest-player variant excludes the holder and only considers players in the same server world. Server held-item helpers accept `MAIN_HAND` and `OFF_HAND`, not `GUI` or `DROPPED`.

## Server-directed dropped items

```java
boolean applied = ServerItemOutlines.setDroppedFor(
        viewer,
        droppedItemEntity,
        EXAMPLE_ITEM,
        OutlineStyle.of("#FFD166")
);
```

If the dropped entity no longer contains the expected item, Butterfly clears that viewer's body outline for the item entity. This does not automatically synchronize a permanent item-type rule to all clients.

## Updating rules

For ongoing equipment-dependent behavior, call the server helper after a relevant equipment change or while performing an appropriately throttled server-side check. A one-time call checks the current equipment; it is not a subscription to future changes.

## Related Pages

- [[Entity Outline Parts]]
- [[Client Outlines]]
- [[Server Outlines]]
- [[Outline Styles]]
