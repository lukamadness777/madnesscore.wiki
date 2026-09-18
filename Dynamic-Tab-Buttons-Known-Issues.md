[Home](Home) › Dynamic Tab Buttons › **Known Issues & Limits**

# Known Issues & Limits

This page documents real, verified behavior of the current implementation — not a wishlist. Read it before you rely on anything beyond "a button appears, and something happens on click."

## `refresh()` only detects instances appearing or disappearing, not their value changing

Internally, the manager tracks active instances by key and only reacts when a key is added or removed:

```java
for (Map.Entry<String, ActiveButton> entry : current.entrySet()) {
    if (!ACTIVE.containsKey(entry.getKey())) {   // only enters for a NEW key
        ACTIVE.put(entry.getKey(), entry.getValue());
        changed = true;
    }
}
```

If a key you returned from `getActiveInstances` already exists in the tracked state, its stored `ItemStack` is **never replaced**, even if the `ItemStack` your source now returns for that same key has changed (stack count, durability, NBT). The check only compares key membership, never the values.

**In practice, this currently has no visible effect for the ODM example on the previous page**, because button rendering uses your source's static `buttonIcon()`, not the per-instance `ItemStack` from `getActiveInstances` — so there's nothing on screen that could go stale. **This becomes a real bug the moment something renders the per-instance stack directly** (e.g. if you change the widget to show the actual equipped item's durability bar, or a stack count badge per instance) — at that point, whatever value the item had when the key first appeared is what stays on screen, indefinitely, with no error or log to point at it.

If your use case needs the icon to reflect live item state, don't rely on this today — either fix the value-comparison in the manager first, or keep using a static icon like the ODM example does.

## The button's "active" (pressed/highlighted) state is unreachable

`DynamicTabButtonWidget` has a boolean `active` field and a `Variant` (`DEFAULT`/`DOWN`) that pick which of the four button textures gets drawn — but the only place that constructs these widgets always passes `active = false` and no `Variant` (implicitly `DEFAULT`):

```java
new DynamicTabButtonWidget(
        guiLeft - 30 - extraOffset, guiTop + 4 + (i * BUTTON_SPACING), BUTTON_SIZE, BUTTON_SIZE,
        entry.source().label(), entry.source().buttonIcon(), false, () -> ...);
```

`active` is a `final` field with no setter, so there's no way to change it after construction either. The "pressed" texture variants exist as assets and rendering code, but are never actually reachable today.

## No limit or scroll if many buttons are active at once

Unlike the Bundled Tabs strip (which caps visible entries and scrolls), buttons here are stacked vertically with no limit — `guiTop + 4 + i * BUTTON_SPACING` for every active instance, from every registered source combined. If enough sources (or enough simultaneous instances from one source) are active at the same time, the lowest buttons will simply run off the bottom of the screen with no scrolling mechanism. Not an issue with a single source like the ODM example; worth checking once more than one source is registered, or once a single source can have several simultaneous instances (roughly 6-8+ combined active buttons is where this starts to matter).

## Any detected change triggers a full inventory screen rebuild

When the manager does detect a change (a key being added or removed), the mixin reacts by calling `resize(...)` on the whole inventory screen — which forces Minecraft to fully re-run `init()`, rebuilding every widget on screen, not just the button row. This is a reasonable way to force a rebuild without direct access to the screen's widget list from outside, but it's not cheap: if your source's active set changes frequently (e.g. every tick, rather than only on equip/unequip), this can show up as stutter or wasted work. For a source like the ODM example, where the key only changes on equip/unequip, this is a non-issue in practice.

---

None of the above blocks the "a button shows up and does something on click" use case — the ODM example on the [Usage](Dynamic-Tab-Buttons-Usage) page works correctly within these limits. They matter once you want the button to reflect live, per-instance item state, or once more than one source/instance is active on screen at the same time.

---

[← Back to Home](Home)
