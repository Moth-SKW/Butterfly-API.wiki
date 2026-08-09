# Bootstrap Helpers

Butterfly API provides two small helpers for initialization code that should only run once:

* `Bootstrap`
* `RunOnce`

## Bootstrap

`Bootstrap` groups one or more initialization steps and prevents them from being executed more than once.

Create one with:

```java
private static final Bootstrap BOOTSTRAP =
        Bootstrap.create();
```

Then run your initialization:

```java
public static void init() {
    BOOTSTRAP.run(
            ModItems::init,
            ModBlocks::init,
            ModSounds::init
    );
}
```

The first call runs every supplied step.

Later calls do nothing.

## Checking Whether It Ran

```java
BOOTSTRAP.hasRun();
```

Returns `true` after the bootstrap successfully runs.

## Return Value

`run(...)` also returns a boolean:

```java
boolean ran = BOOTSTRAP.run(
        ModItems::init,
        ModBlocks::init
);
```

It returns:

```text
true
```

when the initialization runs for the first time.

It returns:

```text
false
```

when the bootstrap has already run.

## RunOnce

`RunOnce` is the smaller version of the same idea.

Create one with:

```java
private static final RunOnce INIT =
        RunOnce.create();
```

Then:

```java
public static void init() {
    INIT.run(() -> {
        // initialization
    });
}
```

## Checking RunOnce

```java
INIT.hasRun();
```

Like `Bootstrap`, `run(...)` returns `true` when the action runs and `false` when it has already run.

## Bootstrap vs RunOnce

Use `Bootstrap` when initialization naturally consists of multiple steps:

```java
BOOTSTRAP.run(
        ModItems::init,
        ModBlocks::init,
        ModEntities::init
);
```

Use `RunOnce` when you simply need to protect one action:

```java
INIT.run(ModItems::register);
```

Both helpers are designed to prevent accidental duplicate initialization.
