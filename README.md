# flintloader-flintmodule-stub

Minimal `FlintModule` stub for Flint Loader mods.

Maven coordinates:

```xml
<dependency>
    <groupId>com.asbestosstar</groupId>
    <artifactId>flintloader-flintmodule-stub</artifactId>
    <version>0.0.1</version>
</dependency>
```

---

## Purpose

This project provides a minimal standalone version of the Flint Loader `FlintModule` API interface.

It exists primarily so developers can:

- compile Flint Loader mods
- publish projects cleanly to Maven Central
- avoid bundling large loader internals
- create lightweight bootstrap integrations
- maintain compatibility with older or custom environments

This artifact is intentionally minimal and only contains the API structures needed for compilation.

It is **not** a replacement for the full Flint Loader runtime.

---

## Included API

The artifact includes the `FlintModule` interface:

```java
package net.flintloader.loader.api;

public interface FlintModule {

	default void earlyInitialization() {}

	void initializeModule();
}
```

---

## How Flint Loader Works

Flint Loader discovers mods using a metadata file:

```text
flintmodule.json
```

Example:

```json
{
  "id": "modid",
  "version": "1.0.0",
  "name": "My Awesome Mod",
  "description": "Example Flint Loader mod",
  "authors": ["Author"],
  "license": "MIT",
  "entryPoints": {
    "main": "org.example.mod.MainMod"
  }
}
```

The `main` entry point must implement:

```java
FlintModule
```

Flint Loader then:

1. Scans mod jars
2. Finds `flintmodule.json`
3. Reads the `entryPoints.main` class
4. Instantiates the class
5. Calls:
   ```java
   earlyInitialization()
   ```
6. Later calls:
   ```java
   initializeModule()
   ```

---

## Example Mod

```java
package org.example.mod;

import net.flintloader.loader.api.FlintModule;

public class ExampleMod implements FlintModule {

    @Override
    public void earlyInitialization() {
        System.out.println("Early initialization");
    }

    @Override
    public void initializeModule() {
        System.out.println("Initialized");
    }
}
```

---

## Example flintmodule.json

```json
{
  "id": "examplemod",
  "version": "1.0.0",
  "name": "Example Mod",
  "description": "Example Flint Loader mod",
  "authors": ["ExampleAuthor"],
  "license": "MIT",
  "entryPoints": {
    "main": "org.example.mod.ExampleMod"
  }
}
```

---

## Building a Mod

1. Add the Maven dependency
2. Implement `FlintModule`
3. Create `flintmodule.json`
4. Place `flintmodule.json` inside the jar root
5. Build your mod jar
6. Place the jar into the mods folder

---

## Important Limitation

This project only provides a minimal API stub.

It does not include:

- Flint Loader runtime
- event bus implementation
- registries
- mixin bootstrap
- Minecraft internals
- networking systems
- rendering APIs
- command systems
- loader implementation

Those are provided by the actual Flint Loader environment.

---

## Why This Exists

Many mod loader APIs are difficult to depend on directly because:

- artifacts may not exist on Maven Central
- repositories may disappear
- loaders bundle unnecessary internals
- old APIs are difficult to compile against cleanly

This project provides a lightweight Maven Central artifact for the Flint Loader `FlintModule` API surface.

---

## License

Apache License 2.0
