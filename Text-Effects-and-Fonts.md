# Text Effects and Fonts

Butterfly API extends Minecraft text rendering with gradients, opacity, shadows, transforms, and shaking. The main entry point is `Texts.builder(...)`; lower-level value objects are in `moth.butterflyapi.text`.

These settings are attached to Minecraft text styles, not a separate UI element. Actual appearance should be verified on each supported client version.

## Gradients

```java
import moth.butterflyapi.text.Texts;
import moth.butterflyapi.text.TextGradient;

var horizontal = Texts.builder("Sunset")
        .gradientHorizontal("#FF6B6B", "#FFD166")
        .build();

var vertical = Texts.builder("Ocean")
        .gradientVertical("#1565C0", "#80D8FF")
        .build();

var angled = Texts.builder("Magic")
        .gradientAdvanced(45.0F, "#9C27B0", "#E040FB", "#80D8FF")
        .build();
```

Gradients require **2–5 colors**. Use `gradient(TextGradient)` to supply a reusable definition or `clearGradient()` to remove one.

## Opacity, transformations, and shadows

```java
var label = Texts.builder("Floating label")
        .textOpacity(0.75F)
        .textOffset(0.0F, -2.0F)
        .rotate(8.0F)
        .shadowColor("#AA000000")
        .shadowOffset(1.0F, 2.0F)
        .shadowOpacity(0.6F)
        .build();
```

- `opacity(float)` and `textOpacity(float)` are equivalent text opacity setters.
- `rotate(float)`, `mirrorX()`, and `mirrorY()` operate through a `TextTransform`.
- `flipLetterX/Y` affect the glyph scope; `flipClusterX/Y` (and `flipTextX/Y`) operate on the cluster scope.
- `shadow(TextShadow)`, `shadowTransform(TextTransform)`, `shadowRotate`, `shadowMirrorX/Y`, and `noShadow()` allow independent shadow styling.
- `clearRenderStyle()` removes Butterfly-specific render styling from the current builder style.

`TextRenderStyle`, `TextTransform`, and `TextShadow` are immutable configuration objects with `with...` methods for reuse.

## Shaky text

```java
import moth.butterflyapi.text.TextShakingOptions;
import moth.butterflyapi.text.ShakyTextProfile;

var shaky = Texts.builder("Unstable!")
        .color("#FF5555")
        .shaky(TextShakingOptions.DEFAULT
                .withStrength(1.5F)
                .withProfile(ShakyTextProfile.WAVE)
                .withSpeed(1.2F))
        .build();
```

Available profiles are `JITTER`, `WAVE`, and `DRIFT`. The options also support `.withSeed(long)` for deterministic effect variation. The shortcut `Texts.shaky("Unstable!")` uses the default effect.

## Fonts

Minecraft still needs the corresponding font resources. Registering a font with Butterfly does **not** generate font JSON or texture assets for you.

```java
import moth.butterflyapi.text.Texts;

var fontId = MOD.font("rune");
Texts.registerFont(fontId);

var runes = Texts.builder("Ancient text")
        .font(fontId)
        .build();
```

Font resource convention:

```text
assets/<modid>/font/rune.json
```

`TextFonts.registeredFonts()` exposes the identifiers that have been registered through the helper. `Texts.font(component, fontId)` can also style an existing Component.

## Notes

Text color/style transformations are rendering features, not gameplay state. Do not call `ClientTexts` or other client-only text drawing classes from a dedicated server.

## Related Pages

- [[Text API]]
- [[Expandable Tooltips]]
- [[Resource Conventions]]
- [[Supported Versions]]
