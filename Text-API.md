# Text API

Butterfly API supplies common Minecraft text creation, formatting, composition, and custom rendering styles through `Texts` and `TextBuilder`. The returned text remains a normal Minecraft `Component` / `MutableComponent`.

This page uses official Mojang mappings.

## Create text

```java
import moth.butterflyapi.text.Texts;
import net.minecraft.network.chat.MutableComponent;

MutableComponent plain = Texts.of("Hello world");
MutableComponent translated = Texts.translatable("message.example_mod.welcome");
MutableComponent colored = Texts.color("Warning!", "#FF5555");
```

A short configured text can be built in one expression:

```java
MutableComponent warning = Texts.of("Danger", text -> text
        .color("#FF5555")
        .bold());
```

## Compose multiple styles

```java
MutableComponent message = Texts.compose(text -> text
        .text("Quest: ").color("#AAAAAA")
        .text("Find the key").color("#FFD166").bold()
        .reset()
        .text("\nReturn to the village."));
```

A builder supports `text`, `literal`, `translatable`, `append`, `line`, `blankLine`, `newline`, `space`, `reset`, and `build`.

**Style behavior:** builder formatting affects the current segment and becomes the style used for subsequent segments. Use `reset()` to start the next segment with `Style.EMPTY`. You can use `buildLines()` to turn newline-separated content into a `List<Component>`.

## Common formatting and interactions

```java
MutableComponent help = Texts.builder("Open guide")
        .color("#80D8FF")
        .underline()
        .openUrl("https://example.com/guide")
        .hover("Click to open")
        .build();
```

Other builder methods include `italic`, `strikethrough`, `obfuscated`, `noColor`, `font`, `runCommand`, `suggestCommand`, `copyToClipboard`, `hover(Component)`, `hover(ItemStack)`, and `insertion`.

Only use click actions where the target Minecraft UI handles click events. A Component containing an `openUrl` click event is not a general-purpose clickable widget.

## Common text colors

```java
int rgb = Texts.rgb("#FF8866");
int argb = Texts.argb("#CCFF8866");
String legacy = Texts.legacyHex("#FF8866");
```

`Texts.color(...)` is useful when you only need solid color. Gradients, opacity, shadows, rotations, and shaking are documented in [[Text Effects and Fonts]].

## Client drawing

Use `ClientTexts` only from the **physical client**:

```java
import moth.butterflyapi.client.text.ClientTexts;

ClientTexts.draw(guiGraphics, message, 8, 8, 0xFFFFFFFF);
ClientTexts.centered(guiGraphics, message, centerX, 8, 0xFFFFFFFF);
```

Client utilities also include `tooltip(...)`, `actionBar(...)`, `title(...)`, and `subtitle(...)`. These are wrappers for the corresponding Minecraft client facilities; they do not synchronize text from a server automatically.

## Related Pages

- [[Text Effects and Fonts]]
- [[Expandable Tooltips]]
- [[Supported Versions]]
