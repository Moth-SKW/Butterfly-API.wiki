# Expandable Tooltips

Butterfly API provides key-expanded tooltip content and key-triggered tooltip actions. These classes are **client-only**, under `moth.butterflyapi.client.text`.

## Hold Shift for more information

When constructing a client-side tooltip list:

```java
import java.util.List;
import moth.butterflyapi.client.text.ExpandableTooltips;
import net.minecraft.network.chat.Component;

ExpandableTooltips.add(tooltip, Component.literal("Extra item details"));
```

This uses the default key, `TooltipExpandKey.SHIFT`. When the key is held, the extra line appears; otherwise Butterfly shows a prompt. The overloads also accept multiple lines, a supplier, or an explicit key.

```java
import moth.butterflyapi.client.text.TooltipExpandKey;

ExpandableTooltips.add(tooltip, TooltipExpandKey.ALT, List.of(
        Component.literal("First detail"),
        Component.literal("Second detail")
));
```

Call these methods while the tooltip is being built, not once when the item is registered.

## Customize the prompt

```java
import moth.butterflyapi.client.text.ExpandableTooltip;

ExpandableTooltip details = ExpandableTooltip.builder(TooltipExpandKey.CONTROL)
        .prompt(Component.literal("Hold Ctrl to inspect"))
        .line("Durability details")
        .line("Crafting hints")
        .build();

details.addTo(tooltip);
```

You can also use `ExpandableTooltips.builder()` and `ExpandableTooltips.add(tooltip, details)`.

## Nested tooltips and actions

```java
ExpandableTooltip details = ExpandableTooltip.builder(TooltipExpandKey.SHIFT)
        .line("Basic information")
        .expandable(TooltipExpandKey.ALT, nested -> nested
                .prompt(Component.literal("Hold Alt for advanced data"))
                .line("Advanced information"))
        .build();

details.addTo(tooltip);
```

The builder also exposes `.action(key, actionName, runnable)` and `.link(key, label, url)`. Actions run on a key's **press transition**, rather than every frame the key is held.

For a standalone action prompt:

```java
import moth.butterflyapi.client.text.TooltipActions;

TooltipActions.link(
        tooltip,
        TooltipExpandKey.CONTROL,
        "Project website",
        "https://example.com"
);
```

URL actions open Minecraft's link confirmation flow. Do not use tooltip actions for server-authoritative changes without appropriate networking and validation.

## Keys

- `TooltipExpandKey.SHIFT`
- `TooltipExpandKey.CONTROL`
- `TooltipExpandKey.ALT`
- `TooltipExpandKey.key("G", keyCode)` for a custom key code
- `TooltipExpandKey.keyBinding(yourKeyBinding)` for a registered key binding
- `TooltipExpandKey.custom(label, pressedSupplier)` for custom input

Set the global default for short overloads with `ExpandableTooltips.setDefaultKey(...)`.

## Lifecycle

Butterfly clears interaction state on client disconnect. These helpers do not install your tooltip callbacks: your item or screen must actually supply a list of components during client tooltip construction.

## Related Pages

- [[Text API]]
- [[Text Effects and Fonts]]
- [[Items]]
