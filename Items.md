# Items

Butterfly API supports compact item registration, configurable item builders, attribute helpers, separate GUI/held models, and custom item progress bars. These examples use official Mojang mappings.

## Create and configure items

```java
import moth.butterflyapi.item.ItemBuilder;
import net.minecraft.world.item.Item;

Item gem = MOD.items().create("gem", Item::new);

Item tool = MOD.items().builder("charged_tool", Item::new)
        .stacksTo(1)
        .durability(450)
        .register();
```

`MOD.itemBuilder("id", Item::new)` is another entry point for the same builder. `settings(properties -> ...)` lets you supply additional Minecraft `Item.Properties` changes. The builder also supports `.attributes(...)` and `.combatAttributes(attackDamage, displayedAttackSpeed)`.

## Displayed attack speed

Vanilla item attack-speed attribute modifiers are relative to the base value of `4.0`. Butterfly's helper accepts the speed you want players to see.

```java
import moth.butterflyapi.item.ItemUtils;

Item fastBlade = MOD.items().builder("fast_blade", Item::new)
        .stacksTo(1)
        .combatAttributes(5.0D, 1.8D)
        .register();

double modifier = ItemUtils.attackSpeedModifier(1.6D);
```

`ItemUtils.combatAttributes(...)` and `ItemUtils.displayedAttackSpeed(...)` are available for lower-level item properties as well.

## Progress bars through the item builder

```java
Item battery = MOD.items().builder("battery", Item::new)
        .stacksTo(1)
        .progress(
                stack -> readChargeFraction(stack),
                bar -> bar.color(0x42A5F5)
                          .visibleWhen(stack -> hasChargeData(stack))
                          .pixelSnap(true)
        )
        .register();
```

`readChargeFraction` and `hasChargeData` are functions **you implement** for your item data; the snippet illustrates the builder call. Normalized progress is `0.0` to `1.0`.

To attach a bar to an already registered item (including a vanilla or third-party item):

```java
MOD.items().progress(
        existingItem,
        stack -> readChargeFraction(stack),
        bar -> bar.color(0x66CCFF)
);
```

## Layered bars

```java
import moth.butterflyapi.item.ItemProgressBarDefinition;
import moth.butterflyapi.item.bar.ItemProgressBars;

ItemProgressBarDefinition layers = ItemProgressBarDefinition
        .builder(stack -> readCycles(stack))
        .colors(0xE63F51, 0x8A4DFF, 0xFFD166)
        .pixelSnap(true)
        .build();

ItemProgressBars.register(existingItem, layers);
```

A layered progress value such as `2.35` represents two completed layers plus 35% progression through the next. The renderer is client-only and bounds its rendering work instead of drawing one bar per completed layer.

For multiple **separate rows**, the existing `ItemProgressBars.register(item, stack -> List.of(ItemProgressBar.of(...), ...))` provider form is also supported.

## Pixel snapping

`pixelSnap(true)` rounds bar widths in pixel steps; `pixelSnap(false)` favors making small nonzero progress visible sooner. Set visibility with `.visibleWhen(...)` to suppress the bar when it doesn't apply.

## Separate GUI and held models

```java
import moth.butterflyapi.item.ItemModelDefinitions;

var models = ItemModelDefinitions.separateGuiAndHeld(MOD.id("twisted_spade"));
String itemDefinition = models.itemDefinitionJson();
String guiModel = models.guiModelJson(MOD.id("item/twisted_spade_gui"));
String heldModel = models.heldModelJson(MOD.id("item/twisted_spade"));
```

These helpers **generate JSON strings**, not files on disk. Save the output in the item-definition/model locations returned by the helper. Validate the final identifiers against your resource files.

## Related Pages

- [[Registration]]
- [[Item Outlines]]
- [[Resource Conventions]]
- [[Text API]]
