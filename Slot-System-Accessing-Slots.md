# Slot System — Accessing Slots

Punto de entrada único: `dev.lukamadness.madnesscore.common.api.slots.SlotsApi`.

## Obtener el componente de slots de una entidad

```java
import dev.lukamadness.madnesscore.common.api.slots.SlotComponent;
import dev.lukamadness.madnesscore.common.api.slots.SlotsApi;

Optional<SlotComponent> optComponent = SlotsApi.getSlotComponent(livingEntity);
```

`getSlotComponent` devuelve un `Optional`, pero en la práctica **siempre está presente**: tanto en Fabric (`FabricSlotAttachment`) como en NeoForge (`NeoForgeSlotAttachment`), `getOrCreate` crea el componente perezosamente si no existía, así que `Optional.empty()` no ocurre por esta vía. El `Optional` existe por contrato de la interfaz `ISlotAttachment`, no porque en runtime pueda faltar.

## Comprobar si existe un slot / grupo concreto

```java
Map<String, SlotGroup> groups = component.getGroups();       // clave = nombre del grupo
SlotGroup ringGroup = groups.get("hand");
if (ringGroup != null) {
    SlotType ringType = ringGroup.getSlots().get("ring");     // clave = nombre del slot
}
```

```java
Map<String, Map<String, SlotInventory>> inv = component.getInventory(); // [grupo][slot] -> inventario real
SlotInventory ringInventory = inv.getOrDefault("hand", Map.of()).get("ring");
boolean exists = ringInventory != null;
```

Estos mapas reflejan **solo** los grupos/slots que fueron asignados a `entity.getType()` vía `slot_assignments` — si tu entidad no tiene ese slot asignado, no aparece.

## Leer el contenido de un slot

```java
if (ringInventory != null) {
    for (int i = 0; i < ringInventory.getContainerSize(); i++) {
        ItemStack stack = ringInventory.getItem(i);
        // ...
    }
}
```

`SlotInventory` implementa `net.minecraft.world.Container`, así que también tenés `isEmpty()`, `getContainerSize()`, etc. de forma estándar.

## Insertar un ItemStack

No hay un método "insert" de alto nivel separado; se usa `Container#setItem` directamente sobre el `SlotInventory`, después de validar con `SlotEquipLogic.canInsert`:

```java
import dev.lukamadness.madnesscore.common.slots.SlotEquipLogic;
import dev.lukamadness.madnesscore.common.api.slots.SlotReference;

SlotReference ref = new SlotReference(ringInventory, 0);
if (SlotEquipLogic.canInsert(stack, ref, livingEntity)) {
    ringInventory.setItem(0, stack.copy());
}
```

`SlotEquipLogic.canInsert` es la validación real que usa la UI del jugador (`PlayerDynamicSlot#mayPlace`) — evalúa la exclusividad con el slot vanilla si el slot es espejo, y los `validator_predicates` del `SlotType` contra `Slottable#canEquip`.

Para el caso concreto de "equipar el primer slot vacío disponible" (uso desde `use()` de un ítem), existe un helper ya hecho:

```java
import dev.lukamadness.madnesscore.common.api.slots.SlotItem;

boolean equipped = SlotItem.equipItem(livingEntity, stack); // busca el primer slot vacío válido en TODOS los inventarios de la entidad
```

## Retirar un ItemStack

```java
ItemStack removed = ringInventory.removeItem(0, ringInventory.getItem(0).getCount()); // saca todo el stack
// o
ItemStack takenNoUpdate = ringInventory.removeItemNoUpdate(0);
// o simplemente vaciarlo:
ringInventory.setItem(0, ItemStack.EMPTY);
```

Antes de permitir que el jugador lo saque manualmente, la UI valida con `Slottable#canUnequip` (por defecto bloquea si el ítem tiene el encantamiento `PREVENT_ARMOR_CHANGE`, salvo en creativo):

```java
boolean canTake = SlotsApi.getSlottable(stack.getItem()).canUnequip(stack, ref, livingEntity);
```

## Comprobar si un slot está vacío

```java
boolean empty = ringInventory.getItem(0).isEmpty();
// o para el inventario completo:
boolean allEmpty = ringInventory.isEmpty();
```

## Iterar TODOS los slots equipados de una entidad de una sola vez

Este es el patrón recomendado cuando no te importa en qué grupo/slot está el ítem, solo querés recorrer todo lo puesto:

```java
component.forEach((SlotReference ref, ItemStack stack) -> {
    if (!stack.isEmpty()) {
        // ...
    }
});
```

También hay atajos ya hechos sobre ese mismo patrón:

```java
boolean wearingItem = component.isEquipped(myItem);                       // por Item
boolean wearingMatching = component.isEquipped(s -> s.is(myTag));         // por Predicate<ItemStack>

List<Pair<SlotReference, ItemStack>> allRings = component.getEquipped(myRingItem);
List<Pair<SlotReference, ItemStack>> everythingEquipped = component.getAllEquipped();
```

## Trabajar con múltiples slots del mismo tipo (`amount > 1`)

Si un `SlotType` tiene `amount > 1` (ej. dos anillos), simplemente iterás el `SlotInventory` por índice como cualquier `Container` — no hay una API distinta para "slots múltiples", es el mismo `SlotInventory`, solo con `getContainerSize() > 1`.

```java
for (int i = 0; i < ringInventory.getContainerSize(); i++) {
    SlotReference ringRef = new SlotReference(ringInventory, i);
    ItemStack ring = ringInventory.getItem(i);
}
```

Ver también: [Slot System — Overview](Slot-System-Overview) · [Slot System — Slot Properties / Restrictions](Slot-System-Properties-Restrictions) · [Slot System — Client / Server](Slot-System-Client-Server)
