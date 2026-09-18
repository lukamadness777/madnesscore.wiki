# Slot System — Examples

Todo el código de estos ejemplos usa clases y métodos reales de MadnessCore, verificados en el código fuente actual.

## Example 1 — Slot básico nuevo (addon propio)

**`data/mymod/slots/waist/pouch.json`**
```json
{
  "icon": "mymod:gui/slots/pouch",
  "order": 0,
  "amount": 1
}
```

**`data/mymod/slots/waist/group.json`**
```json
{ "order": 500 }
```

**`data/mymod/slot_assignments/pouch.json`**
```json
{
  "entities": ["minecraft:player"],
  "slots": ["waist/pouch"]
}
```

**Tag de validación** (predicado por defecto `madnesscore:tag`) — `data/madnesscore/tags/item/waist/pouch.json`:
```json
{
  "values": ["mymod:leather_pouch"]
}
```

> El tag va bajo el namespace `madnesscore`, no `mymod` — ver [Slot Properties / Restrictions](Slot-System-Properties-Restrictions).

## Example 2 — Slot de equipamiento con `Slottable` propio

```java
public class LeatherPouchItem extends SlotItem {
    public LeatherPouchItem(Properties props) {
        super(props); // ya se auto-registra como Slottable de sí mismo
    }

    @Override
    public void onEquip(ItemStack stack, SlotReference slot, LivingEntity entity) {
        if (entity instanceof Player player) {
            player.sendSystemMessage(Component.literal("Bolsa equipada"));
        }
    }

    @Override
    public Multimap<Holder<Attribute>, AttributeModifier> getModifiers(ItemStack stack, SlotReference slot,
            LivingEntity entity, ResourceLocation slotIdentifier) {
        Multimap<Holder<Attribute>, AttributeModifier> map = Multimaps.newMultimap(Maps.newLinkedHashMap(), ArrayList::new);
        map.put(Attributes.LUCK, new AttributeModifier(
                ResourceLocation.fromNamespaceAndPath("mymod", "pouch_luck"), 1.0, AttributeModifier.Operation.ADD_VALUE));
        return map;
    }
}
```

Puesto que extiende `SlotItem`, el jugador puede simplemente hacer click derecho con la bolsa en mano para que se equipe automáticamente en el primer slot vacío válido (`SlotItem#use` → `equipItem`).

## Example 3 — Múltiples slots relacionados (dos anillos)

Ya existe en el propio MadnessCore: `hand/ring` y `offhand/ring`, ambos con `amount: 1` (un anillo cada uno). Si en cambio quisieras **un solo slot con dos posiciones**, la definición sería:

```json
{
  "icon": "mymod:gui/slots/ring",
  "amount": 2
}
```

Y accederlas:

```java
SlotInventory ringInv = component.getInventory().get("hand").get("ring");
for (int i = 0; i < ringInv.getContainerSize(); i++) { // 2
    ItemStack ring = ringInv.getItem(i);
}
```

## Example 4 — Leer y escribir slots durante gameplay (ej. un comando propio)

```java
public static int giveToFirstEmptySlot(ServerPlayer player, ItemStack stack) {
    boolean equipped = SlotItem.equipItem(player, stack);
    if (!equipped) {
        player.sendSystemMessage(Component.literal("No hay slots libres para ese objeto"));
    }
    return equipped ? 1 : 0;
}

public static void clearRing(ServerPlayer player) {
    SlotsApi.getSlotComponent(player).ifPresent(component -> {
        Map<String, SlotInventory> handGroup = component.getInventory().get("hand");
        if (handGroup != null) {
            SlotInventory ring = handGroup.get("ring");
            if (ring != null) {
                ring.clearContent();
                SlotNetworking.syncToTrackers(player); // forzar sync inmediato tras un cambio manual
            }
        }
    });
}
```

## Example 5 — Integración con otro sistema de MadnessCore

Se verificó una integración real y directa entre el Slot System y **encantamientos vanilla** (no es un sistema propio de MadnessCore, pero es la única integración cross-system confirmada en el código auditado): `MixinEnchantmentHelperSlots` hace que `EnchantmentHelper.runIterationOnEquipment` **también** recorra los ítems puestos en slots dinámicos (no solo en los `EquipmentSlot` vanilla), siempre que el slot no esté espejado con un `EquipmentSlot` real (para no duplicar):

```java
// Esto ya sucede automáticamente para CUALQUIER ítem puesto en un slot dinámico:
// si tiene el encantamiento X con EquipmentSlotGroup.ANY o .ARMOR, el efecto de X se evalúa
// igual que si estuviera en un slot de armadura vanilla.
```

No se encontró, dentro del código auditado, ninguna integración directa y explícita entre el Slot System y los sistemas de **Bloodlines, Families, Species, Character Customization o Skills** de MadnessCore (más allá de que `SkillEquipmentLocks`/`MixinArmorSlotSkillLock` interceptan el mismo método vanilla `ArmorSlot#mayPlace` que usa el Slot System, pero por una razón distinta y sin llamar a ninguna API del Slot System). Si tu addon necesita esa integración, hoy tendría que construirla escuchando `SlotEquipCallback`/`SlotUnequipCallback` desde el otro sistema.

Ver también: [Slot System — Overview](Slot-System-Overview) · [Slot System — Known Limitations](Slot-System-Known-Limitations)
