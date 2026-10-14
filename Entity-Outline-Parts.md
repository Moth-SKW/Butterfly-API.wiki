# Entity Outline Parts

Outline individual rendered parts of an entity instead of applying one outline style to its combined silhouette. `EntityOutline` is a value object built from `EntityOutlinePart` and `OutlineStyle`.

## Build a per-part outline

```java
import moth.butterflyapi.outline.EntityOutline;
import moth.butterflyapi.outline.OutlineStyle;
import net.minecraft.world.entity.EquipmentSlot;

EntityOutline styles = EntityOutline.builder()
        .body(OutlineStyle.of("#F72585"))
        .armor(EquipmentSlot.HEAD, OutlineStyle.of("#4CC9F0"))
        .armor(EquipmentSlot.CHEST, OutlineStyle.of("#FFD166"))
        .mainHand(OutlineStyle.of("#7CFF6B"))
        .offHand(OutlineStyle.of("#C77DFF"))
        .build();
```

Apply the result on the logical server:

```java
ServerOutlines.set(targetEntity, styles);
```

Or client-side:

```java
ClientOutlines.set(targetEntity, styles);
```

## Available parts

`EntityOutlinePart` provides:

- `BODY`
- `ARMOR_HEAD`, `ARMOR_CHEST`, `ARMOR_LEGS`, `ARMOR_FEET`
- `MAIN_HAND`, `OFF_HAND`
- `FEATURES` (other contributed render features)

The builder includes `.armor(style)` for all four armor slots, `.heldItems(style)` for both hands, `.features(style)`, and `.attached(style)` for all parts.

**Important:** `ServerOutlines.set(entity, style)` remains the combined-silhouette shortcut; `EntityOutline.attached(style)` is the explicit all-parts form. For separate colors, use the builder form.

## Set or clear a single part

```java
import moth.butterflyapi.outline.EntityOutlinePart;

ServerOutlines.setPart(targetEntity, EntityOutlinePart.MAIN_HAND, OutlineStyle.of("#00FFAA"));
ServerOutlines.clearPart(targetEntity, EntityOutlinePart.MAIN_HAND);

ServerOutlines.setArmor(targetEntity, EquipmentSlot.HEAD, OutlineStyle.of("#FFAA00"));
```

Viewer-specific counterparts include `ServerOutlines.setPartFor(viewer, entity, part, style)` and `clearPartFor(...)`. Client helpers include `ClientOutlines.setPart(...)`, `clearPart(...)`, `setArmor(...)`, and `clearArmor(...)`.

## Outline wearers of an armor item

```java
int affected = ServerOutlines.setArmorOnWearers(
        serverLevel,
        exampleHelmetItem,
        EquipmentSlot.HEAD,
        OutlineStyle.of("#FFD166")
);
```

This applies to **currently loaded living entities** wearing the specified item in that slot. It does not install a permanent equipment-change watcher. Reevaluate when equipment changes if that behavior is required.

## Notes

Per-part rendering depends on the relevant model/layer being captured. Different entity renderers and different Minecraft versions may require visual verification.

## Related Pages

- [[Outline API]]
- [[Outline Styles]]
- [[Server Outlines]]
- [[Client Outlines]]
- [[Item Outlines]]
