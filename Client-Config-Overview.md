# Client Config — Overview

> **Client only:** `ConfigEntryPoint` lives in `common.client.api.config`. It integrates a mod's pages and options into the MadnessCore options screen on a client. Do not reference this API from common/server code.

## What it is

`ConfigEntryPoint` is the hook MadnessCore uses to ask a mod to register its configuration UI. The hook receives a `ConfigBuilder`; your implementation adds one or more mod option sections and pages through that builder.

```java
package example.client;

import dev.lukamadness.madnesscore.common.client.api.config.ConfigEntryPoint;
import dev.lukamadness.madnesscore.common.client.api.config.structure.ConfigBuilder;

public final class ExampleConfigEntryPoint implements ConfigEntryPoint {
    @Override
    public void registerConfigLate(ConfigBuilder builder) {
        // Add your mod's config UI here.
    }
}
```

`registerConfigLate(ConfigBuilder)` is required. `registerConfigEarly(ConfigBuilder)` is an optional default method and does nothing unless overridden. The API exposes no methods for opening the screen or saving configuration globally; it provides registration hooks and builder interfaces.

## Registration lifecycle

The entry point is discovered on the client and then called during config assembly. In the Fabric implementation, MadnessCore discovers the `madnesscore:config_api_user` entrypoint and finalizes the assembled config. Keep the entry point and every type it references in a client source set so a dedicated server never loads client classes.

The callback creates the UI description. A typical flow is:

1. Register a `ModOptionsBuilder` for your mod.
2. Create an `OptionPageBuilder` and option builders with `ConfigBuilder`.
3. Add the page to the mod options and return.

See [Usage](Client-Config-Usage) for a complete Fabric example and the available builder signatures.

## What the API does not imply

- It does not make configuration server-authoritative or synchronize values to a server.
- It does not provide a config file format or persistence mechanism by itself; bind options to your own storage.
- It is not a server-safe API. The package and its builders reference Minecraft client UI types.
- The public interface is in `common.client`, but automatic discovery is loader integration. The repository currently contains discovery for Fabric; do not assume the same entrypoint metadata works on NeoForge.

See [Usage](Client-Config-Usage) for registration and binding, and [Home](Home) for other documented APIs.
