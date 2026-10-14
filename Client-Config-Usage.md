# Client Config — Usage

> **Client only:** place the entry point and its implementation in client-only code. It references `net.minecraft.client` UI classes and must not be loaded on a dedicated server.

## 1. Implement the entry point

This example contributes one integer option. The callback signatures and builder methods below are from the public `ConfigEntryPoint` API.

```java
package example.client;

import dev.lukamadness.madnesscore.common.client.api.config.ConfigEntryPoint;
import dev.lukamadness.madnesscore.common.client.api.config.structure.ConfigBuilder;
import dev.lukamadness.madnesscore.common.client.api.config.structure.ModOptionsBuilder;
import dev.lukamadness.madnesscore.common.client.api.config.structure.OptionPageBuilder;
import net.minecraft.network.chat.Component;
import net.minecraft.resources.ResourceLocation;

public final class ExampleConfigEntryPoint implements ConfigEntryPoint {
    private static final ResourceLocation HUD_SCALE =
            ResourceLocation.fromNamespaceAndPath("examplemod", "hud_scale");

    @Override
    public void registerConfigLate(ConfigBuilder builder) {
        ModOptionsBuilder modOptions = builder.registerOwnModOptions();

        OptionPageBuilder page = builder.createOptionPage()
                .setName(Component.literal("General"))
                .addOption(builder.createIntegerOption(HUD_SCALE)
                        .setName(Component.literal("HUD scale"))
                        .setTooltip(Component.literal("Scale used by the client HUD."))
                        .setRange(50, 150, 10)
                        .setDefaultValue(100)
                        .setBinding(value -> ClientConfig.setHudScale(value),
                                () -> ClientConfig.getHudScale()));

        modOptions.addPage(page);
    }
}
```

`registerOwnModOptions()` uses the mod ID passed to the entry point by loader integration and looks up its metadata. If you need a separate config section, use the exact public overload:

```java
ModOptionsBuilder section = builder.registerModOptions("examplemod", "Example Mod", "1.0.0");
```

Or use `builder.registerModOptions("examplemod")` to request metadata lookup for that ID. A section must have a nonempty name and version and at least one page, option replacement, or option overlay by build time.

The `setBinding(save, load)` binding applies the edited value through `save` and reads the current value through `load`. Connect those functions to your own client configuration storage; the entry point does not create or persist a config file for you.

## 2. Register it on Fabric

In your `fabric.mod.json`, declare the entry point under the same namespaced key used by MadnessCore:

```json
{
  "entrypoints": {
    "madnesscore:config_api_user": [
      "example.client.ExampleConfigEntryPoint"
    ]
  }
}
```

Keep this class in a client-only source set. Fabric Loader instantiates entrypoint classes through its entrypoint mechanism. The repository's Fabric integration identifies the provider mod ID and uses its metadata name for the section label where available.

## 3. Optional early hook

Override `registerConfigEarly` only if you have a concrete reason to contribute in the early registration pass. Its exact signature is:

```java
@Override
public void registerConfigEarly(ConfigBuilder builder) {
    // Register early config UI with the same builder API.
}
```

The interface supplies an empty default implementation. Most integrations should use `registerConfigLate`.

## Limits and behavior to account for

- The `ConfigEntryPoint` interface is client-only. Keep references to it, `ConfigBuilder`, `Screen`, `Component`, and client config classes out of common/server initialization.
- The documented automatic discovery key is `madnesscore:config_api_user`; the source confirms it in the Fabric client integration. The repository does not show a corresponding NeoForge discovery path, so this example is Fabric-specific.
- A callback failure or duplicate config ID is treated as a config assembly failure by MadnessCore and can crash the client. Give each registered section a unique config ID.
- `registerOwnModOptions()` uses the entry point's owning mod ID. `registerModOptions(String)` resolves metadata for the requested ID; the overload with name and version avoids that lookup.
- A section needs a nonempty name and version and must contribute at least one page, replacement, or overlay. An empty registration is invalid.
- This hook only adds UI to the MadnessCore options screen. Persistence, validation against server rules, and network synchronization are responsibilities of your mod.

See [Overview](Client-Config-Overview) for scope and lifecycle.
