[Home](Home) › Dynamic Tab Buttons › **Overview**

# Dynamic Tab Buttons — Overview

`DynamicTabButtonManager` lets your mod add its own button next to the inventory screen (normal or creative) — the same area on the left of the screen where the [Bundled Tabs](Bundled-Tabs-Overview) strip lives, which is why the two features coordinate their horizontal offset (see [Usage](Dynamic-Tab-Buttons-Usage)). A button only appears while your own condition says it should, and clicking it runs whatever action you define — opening a custom screen, sending a packet, anything.

It's entirely `common`-side infrastructure: no per-loader code, driven by three mixins on vanilla inventory screens that MadnessCore already wires up for you.

## Core pieces

| Piece | Responsibility |
|---|---|
| `DynamicTabButtonSource` | The interface **you** implement. Tells the manager: an id, a label, an icon, which "instances" are currently active for the player, and what happens on click. |
| `DynamicTabButtonManager` | The registry and per-tick driver. `register(source)` adds your source; internally it polls all registered sources every client tick while an inventory screen is open and builds the button row. |
| `DynamicTabButtonWidget` | The actual button widget drawn on screen. You never construct this yourself. |
| `SimpleDynamicTabButtonSource` | A builder-style helper for implementing `DynamicTabButtonSource` without writing a full class — an alternative to implementing the interface directly. |

## The `DynamicTabButtonSource` contract

```java
public interface DynamicTabButtonSource {
    String sourceId();
    Map<String, ItemStack> getActiveInstances(LocalPlayer player);
    Component label();
    ItemStack buttonIcon();
    void onClick(String instanceKey);
}
```

- **`sourceId()`** — a stable, unique id for your source.
- **`getActiveInstances(player)`** — return an empty map when your button shouldn't show at all; return one entry per simultaneously-active "instance" if more than one can exist at once (e.g. multiple equipped gadgets). The **keys** are what the manager actually diffs between ticks to decide whether to add/remove a button — see [Known Issues & Limits](Dynamic-Tab-Buttons-Known-Issues) for exactly what that does and doesn't react to.
- **`label()` / `buttonIcon()`** — static per-source display data, shown for every button this source produces (see [Known Issues & Limits](Dynamic-Tab-Buttons-Known-Issues) for what this means in practice).
- **`onClick(instanceKey)`** — called when the player clicks the button, with the key of the specific instance clicked.

---

Next: [Usage](Dynamic-Tab-Buttons-Usage).
