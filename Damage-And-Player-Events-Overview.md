# Damage and Player Events — Overview

This section documents two listener APIs in MadnessCore: `DamageApi` in `common.api.damage` and `PlayerApi` in `common.api.player`. They use static listener registration; there is no general-purpose event bus involved.

> The signatures and behavior below reflect the current MadnessCore source. Damage modification and player death/respawn callbacks are server-side. The post-damage observer has no explicit side guard and runs wherever vanilla `LivingEntity#hurt` returns `true`.

## APIs at a glance

| API | Listener | What it reports | Side |
|---|---|---|---|
| `DamageApi.onDamage(...)` | `DamageListener` | A hit after `LivingEntity#hurt` returned `true`. | Any side on which that successful `hurt` call runs; not explicitly server-only. |
| `DamageApi.onDamageModify(...)` | `DamageModifyListener` | An accepted incoming hit before vanilla applies it; can change the amount or cancel the hit. | Server only. |
| `PlayerApi.onPlayerDeath(...)` | `PlayerDeathListener` | A real player death, once, after MadnessCore's death handling. | Server only. |
| `PlayerApi.onPlayerRespawn(...)` | `PlayerRespawnListener` | The post-death respawn player instance, once. | Server only. |

## Damage event timing

`DamageModifyListener` runs from the common `LivingEntity#hurt` mixin after the vanilla early checks that reject dead entities and fire damage against fire resistance. It also runs after MadnessCore's damage-immunity check. A hit rejected by those checks never reaches the modify listener. The damage immunity check evaluates the incoming amount before any listener changes it.

Modify listeners share one `DamageModifyEvent`. Lower priority numbers run first; equal priorities retain registration order. A cancellation stops dispatch to later listeners. On NeoForge, the modified amount is in place before NeoForge's incoming-damage event runs.

`DamageListener` is an observer at the return of `LivingEntity#hurt`; it fires only when that call returns `true`. It cannot cancel or change damage. It receives the amount supplied to `hurt` after any successful modification listener changed it. Hits blocked by vanilla checks, damage immunity, or a modify listener do not produce this callback.

## Player event timing

`PlayerDeathListener` is dispatched once for a real `ServerPlayer` death, after MadnessCore's own death handler has run. It receives the original `DamageSource`. This observer cannot prevent or undo the death.

`PlayerRespawnListener` is dispatched once after that player actually respawns and receives the new, post-respawn `ServerPlayer`. Returning from the End is not treated as a death respawn. This observer cannot veto respawning and does not receive the old player instance.

The current player event dispatch is routed through `IdentityDeathHandler`; the callbacks report death and respawn independently of whether Identity reroll gamerules are enabled.

## Limits

- Registrations are static for the process lifetime. These APIs expose no unregister, replace, or per-world listener operation.
- Each registration adds a listener; repeated registration causes repeated callbacks. The registration methods reject `null`.
- Listener exceptions are not caught by these dispatch loops and can interrupt dispatch.
- `DamageApi.fireDamage`, `DamageApi.fireDamageModify`, `PlayerApi.firePlayerDeath`, and `PlayerApi.firePlayerRespawn` are public for internal cross-package dispatch. They are plumbing methods, not methods addons should invoke.
- The post-damage observer has no explicit client/server guard in its dispatch path. Keep its callback safe for the side on which `hurt` is called, and use the pre-damage event when server-authoritative modification is needed.

See [Usage](Damage-And-Player-Events-Usage) for registration examples.
