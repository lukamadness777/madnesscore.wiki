# Entity Appearance — Overview

`EntityAppearanceApi` (`dev.lukamadness.madnesscore.common.api.appearance`) resolves and applies skin, hair, and eye colors for server entities through a priority-ordered provider list. A provider can adapt a custom entity or another mod's appearance system to MadnessCore's common `EntityAppearance` value.

> This is a server-side data API. The methods require a `MinecraftServer`, and the API does not render colors or synchronize provider data to clients by itself.

## Core types

| Type | Purpose |
|---|---|
| `EntityAppearanceApi` | Register providers, resolve an entity appearance, or ask a provider to apply one. |
| `EntityAppearanceProvider` | Declare which entities a provider supports, resolve a value, and optionally apply a value. |
| `EntityAppearance` | Immutable skin/hair/eye ARGB colors plus an optional `HairLength`. |
| `EntityAppearance.HairLength` | `BALD`, `SHORT`, `MEDIUM`, or `LARGE`; used when an appearance system supports hair length. |

## Built-in providers

The API registers two defaults: `PlayerAppearanceProvider` reads an online `ServerPlayer`'s config from `AppearanceStore`, and `VanillaMobAppearanceProvider` returns fixed color values for Villager, Vindicator, Evoker, Illusioner, and Pillager. Neither default provider implements `apply`, so they do not accept appearance writes.

A provider registered by an addon is inserted at the front of the list, ahead of defaults and earlier providers. For reads, the first supporting provider that returns a present value wins. For writes, the first supporting provider whose `apply` returns `true` wins.

## Side behavior

- `registerProvider`, `getAppearance`, and `setAppearance` are common methods, but resolving and applying require server-side objects and a `MinecraftServer`; use them from server code.
- The API has no client entry point and does not send appearance data over the network.
- A provider may update another mod's own server-side appearance data; that mod's synchronization/rendering behavior remains its responsibility.

See [Usage](Entity-Appearance-Usage) for lookup, writes, and a complete provider example.
## Limits

- Providers are held in a static `ArrayList`; registration is unsynchronized and has no unregister or replace operation. Register once during common initialization, before concurrent queries.
- Registering the same provider more than once adds duplicate entries. Provider exceptions are not caught by the API.
- The UUID overload searches entities in loaded server levels only; it cannot resolve offline players or unloaded entities.
- The built-in providers only resolve online players with a stored appearance config and five vanilla mob types. Their default `apply` returns `false`.
- `EntityAppearanceApi` does not persist provider data, synchronize it to clients, or alter rendering. Providers must use the target system's storage, and that system must handle its own client sync/rendering.
- The `EntityAppearance` record constructor does not validate or normalize colors. `colorsOnly` forces opacity and leaves hair length unset.