# Math Utilities

Butterfly API contains small, reusable math helpers under `moth.butterflyapi.math`. Examples here use **official Mojang mappings** (`Vec3`, `AABB`, `BlockPos`).

## Angles and rotations

```java
import moth.butterflyapi.math.Angles;
import moth.butterflyapi.math.YawPitch;

var radians = Angles.radians(90.0D);
var facing = Angles.direction(45.0D, -15.0D);
YawPitch rotation = Angles.lookAt(sourcePosition, targetPosition);
```

`Angles` also includes wrapping, angle differences, interpolation, and `yaw` / `pitch` extraction. `YawPitch` represents yaw and pitch with helpers to produce a direction vector.

## Vectors

```java
import moth.butterflyapi.math.Vecs;
import net.minecraft.world.phys.Vec3;

Vec3 direction = Vecs.safeNormalize(new Vec3(1.0D, 0.0D, 2.0D));
Vec3 middle = Vecs.midpoint(from, to);
Vec3 reflected = Vecs.reflect(incoming, surfaceNormal);
```

Other helpers cover horizontal projections, interpolation, length clamping, segments, and point-to-segment distance.

## Local 3D basis

`Basis3` constructs an orthonormal frame from a forward direction, useful for placing things around a projectile, character, or emitter:

```java
import moth.butterflyapi.math.Basis3;

Basis3 basis = Basis3.fromForward(forwardDirection);
Vec3 offset = basis.offset(2.0D, 1.0D, 0.5D);
Vec3 circleOffset = basis.radialDegrees(90.0D, 2.0D);
```

`offset(forward, right, up)` returns an offset vector, not an absolute world position. Add it to the center/origin as needed.

## Bounding boxes

```java
import moth.butterflyapi.math.Boxes;
import net.minecraft.world.phys.AABB;

AABB region = Boxes.around(center, 2.0D);
AABB tunnel = Boxes.between(from, to, 0.5D);
```

`Boxes` also provides entity boxes, block-position boxes, center, and size.

## Motion and sampling

`Motion` supplies velocity, impulse, push/pull, and look-direction operations. `Sampling` provides points on circles/arcs and yaw/pitch spread directions. These operate on ordinary Minecraft values and entities rather than a custom physics engine.

## Scalar helpers

```java
import moth.butterflyapi.math.Scalars;

double t = Scalars.clamp01(progress);
double value = Scalars.mapClamped(distance, 0.0D, 32.0D, 1.0D, 0.0D);
double next = Scalars.approach(current, target, maxStep);
```

Also available: clamping, interpolation, inverse lerp, near-equality, rounding, and powers.

## Related Pages

- [[Quick Start]]
- [[Particle API]]
- [[Supported Versions]]
