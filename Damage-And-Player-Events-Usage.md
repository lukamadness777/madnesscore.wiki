# Damage and Player Events — Usage

Register listeners from your mod's common initialization code. The examples below use the current public classes and method signatures.

## Observe a landed hit

`DamageListener` receives any `LivingEntity` victim, the vanilla `DamageSource`, and the amount passed into the successful `hurt` call (including a value changed by a modify listener).

```java
import dev.lukamadness.madnesscore.common.api.damage.DamageApi;
import net.minecraft.world.damagesource.DamageSource;
import net.minecraft.world.entity.LivingEntity;

public final class CombatEvents {
    private CombatEvents() {}

    public static void register() {
        DamageApi.onDamage(CombatEvents::onDamage);
    }

    private static void onDamage(LivingEntity victim, DamageSource source, float amount) {
        // This runs only when LivingEntity#hurt returned true.
        // The dispatch has no explicit side guard, so check the level before server-only work.
        if (victim.level().isClientSide) {
            return;
        }

        // Handle a landed hit here.
    }
}
```

The callback is observational: it cannot cancel the hit or alter its amount. The amount is not recalculated after armor or other later damage processing; it is the `hurt` amount after MadnessCore's pre-damage modification.

## Change or cancel an incoming hit

`DamageModifyEvent` exposes the victim, full `DamageSource`, attacker shortcuts, damage type, original amount, and current amount. Set a new non-negative amount or cancel the hit entirely.

```java
import dev.lukamadness.madnesscore.common.api.damage.DamageApi;
import dev.lukamadness.madnesscore.common.api.damage.DamageModifyEvent;
import net.minecraft.world.damagesource.DamageTypes;

public final class DamageRules {
    private DamageRules() {}

    public static void register() {
        DamageApi.onDamageModify(DamageRules::modifyDamage);
    }

    private static void modifyDamage(DamageModifyEvent event) {
        if (event.damageType().is(DamageTypes.FALL)) {
            event.setAmount(event.amount() * 0.5F);
        }

        if (event.attacker() != null && event.attacker().getTags().contains("example:immune")) {
            event.cancel();
        }
    }
}
```

To choose an explicit priority, pass an `int` before the listener. Lower values run first; equal values run in registration order. The overload without a priority uses `DamageApi.PRIORITY_DEFAULT` (`0`). All listeners see the same event, so each listener reads the current amount left by the previous one.

```java
DamageApi.onDamageModify(-10, DamageRules::modifyDamage);
```

Calling `setAmount` with a negative number clamps it to `0`. Zero is still a hit: vanilla can retain its hurt animation, knockback, and invulnerability-frame behavior. Call `cancel()` to suppress the hit entirely; `hurt` then returns `false`, and later modify listeners are skipped. `NaN` throws `IllegalArgumentException`.

This callback runs only on the server and only after vanilla has accepted the hit past the relevant early checks and MadnessCore damage immunity. Thus listeners cannot modify a hit blocked by invulnerability, an already-dead victim, fire resistance, or that immunity check. `DamageModifyEvent` is created internally and has no public constructor.

## Listen for real player death and respawn

These callbacks are server-side and take `ServerPlayer`. Register them in common initialization; do not call the public `fire...` dispatch methods yourself.

```java
import dev.lukamadness.madnesscore.common.api.player.PlayerApi;
import net.minecraft.server.level.ServerPlayer;
import net.minecraft.world.damagesource.DamageSource;

public final class PlayerEvents {
    private PlayerEvents() {}

    public static void register() {
        PlayerApi.onPlayerDeath(PlayerEvents::onDeath);
        PlayerApi.onPlayerRespawn(PlayerEvents::onRespawn);
    }

    private static void onDeath(ServerPlayer player, DamageSource source) {
        // The real player death has already happened.
    }

    private static void onRespawn(ServerPlayer player) {
        // This is the new player instance after a death respawn.
    }
}
```

Death fires exactly once per real player death, never for other living entities. Respawn fires exactly once after the player who died returns, not when returning from the End. The death callback receives the loader's original `DamageSource`; the respawn callback receives only the new player instance. Neither callback can cancel its event.

## Side and lifecycle notes

- `onDamageModify`, `onPlayerDeath`, and `onPlayerRespawn` dispatch on the logical server.
- `onDamage` follows successful calls to vanilla `LivingEntity#hurt`; its mixin has no explicit side filter. Guard server-only actions with `!victim.level().isClientSide`.
- Register listeners once during mod initialization. Registrations are process-global, have no removal API, and duplicate registrations produce duplicate callbacks.
- Listener exceptions are not swallowed by the API and can stop the current dispatch.
- The `fire...` methods are public only to let MadnessCore's mixin/event handler call across packages. They are internal dispatch plumbing, not addon registration or invocation points.
