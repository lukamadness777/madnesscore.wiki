# Slot System — Slot Properties / Restrictions

## Predicados (`SlotsApi.SlotPredicate`)

Un predicado decide si un `ItemStack` puede entrar/moverse/mostrarse en un slot. Se registran globalmente por `ResourceLocation` y un `SlotType` referencia predicados **por ID**, no por instancia directa:

```java
public interface SlotPredicate {
    Boolean test(ItemStack stack, SlotReference ref, LivingEntity entity); // puede devolver null = "no decide"
}

SlotsApi.registerSlotPredicate(ResourceLocation.fromNamespaceAndPath("mymod", "my_predicate"),
        (stack, ref, entity) -> stack.is(MyTags.MY_ACCESSORY) ? true : null);
```

Un `Set<ResourceLocation>` de predicados se evalúa con `SlotsApi.evaluatePredicateSet(...)`: recorre la lista en orden y devuelve el **primer resultado no-null**; si ninguno decide, el resultado final es `false`.

Predicados ya registrados por MadnessCore:

| ID | Comportamiento |
|---|---|
| `madnesscore:all` | Siempre `true`. |
| `madnesscore:none` | Siempre `false`. |
| `madnesscore:tag` | `true` si el `ItemStack` tiene el tag `#<namespace>:<group>/<name>` (calculado a partir del `SlotType` del slot) o el tag `#<namespace>:all`; si no, devuelve `null` (no decide, deja pasar a otros predicados de la lista). |
| `madnesscore:glider` | Devuelve `true` si el ítem puede usarse para planear (`ElytraSlots.isGlider`); si no, devuelve `null`. |

Estos cuatro predicados ya registrados cubren distintos usos; para calificar con el predicado por defecto `madnesscore:tag`, un ítem debe tener el tag correspondiente — por ejemplo, para que entre en `head/hat`, necesita `#madnesscore:head/hat` (o `#madnesscore:all`).

Los tres tipos de conjunto de predicados por `SlotType` son independientes:

- `validator_predicates` → decide si el ítem **puede entrar** al slot (usado por `SlotEquipLogic.canInsert`).
- `quick_move_predicates` → decide si el shift-click puede mover el ítem a ese slot (evaluado en el código de la UI del inventario, fuera del alcance de esta página — MadnessCore solo almacena el set, no se documenta acá el algoritmo de quick-move porque no forma parte de la API `common`).
- `tooltip_predicates` → decide si el slot se lista en el tooltip de "este objeto acepta: ...".

## Restricciones por tag (validación real de un ítem)

Para que tu ítem entre en un slot con el predicado por defecto, alcanza con darle el tag correspondiente en tu datapack (`data/<namespace>/tags/item/<slot_id_con_barra_reemplazada_o_no>.json` — el tag se resuelve como `ResourceLocation.fromNamespaceAndPath(MOD_ID, slotType.getId())`, donde `MOD_ID` siempre es `madnesscore`, **no** el namespace de tu propio mod. Esto significa que los tags de validación de slot viven siempre bajo el namespace `madnesscore`, sin importar qué mod define el `SlotType`.

## Tamaño de un slot: fijo por datapack, pero variable en runtime vía atributos

El `amount` del JSON es solo el **tamaño base** (`SlotInventory#baseSize`). El tamaño real (`getContainerSize()`) se recalcula dinámicamente aplicando `AttributeModifier`s sobre un atributo sintético por slot (`SlotAttributes.SlotEntityAttribute`), con la fórmula estándar de vanilla (`ADD_VALUE` → `ADD_MULTIPLIED_BASE` → `ADD_MULTIPLIED_TOTAL`):

```java
import dev.lukamadness.madnesscore.common.api.slots.SlotComponent;
import com.google.common.collect.HashMultimap;
import com.google.common.collect.Multimap;
import net.minecraft.world.entity.ai.attributes.AttributeModifier;
import net.minecraft.resources.ResourceLocation;

Multimap<String, AttributeModifier> mods = HashMultimap.create();
mods.put("hand/ring", new AttributeModifier(
        ResourceLocation.fromNamespaceAndPath("mymod", "extra_ring_slot"),
        1.0, AttributeModifier.Operation.ADD_VALUE));

component.addTemporaryModifiers(mods);   // se pierde en el próximo tick sin "cache" -- ver nota abajo
component.addPersistentModifiers(mods);  // se marca como persistente, no se limpia con clearCachedModifiers()
component.removeModifiers(mods);
```

La clave del `Multimap` es literalmente `"<grupo>/<slot>"` (`LivingEntitySlotComponent#forEachTargetInventory` la separa por `/` y descarta cualquier entrada que no tenga al menos 2 partes). Si crece el tamaño y sobran stacks (porque el modificador se quitó), los ítems que quedan fuera de rango se devuelven al inventario del jugador o se tiran al mundo — nunca se destruyen silenciosamente.

> **Nota sobre "temporary" vs "persistent":** ambos llaman internamente a `addModifier`, la única diferencia real es que `addPersistentModifier` además registra el modificador en un `Set` de persistentes que **no** es limpiado por `clearCachedModifiers()`. Ninguno de los dos se serializa a NBT — el tamaño extra depende de que quien lo otorgó lo vuelva a aplicar (por ejemplo, en el equip de otro ítem vía `Slottable#getModifiers`, que se reaplica cada tick mientras el ítem esté puesto).

## Modificadores de atributos que un ítem aporta *al mundo* mientras está en un slot

Esto es distinto del tamaño del slot: es cómo un ítem equipado le da, por ejemplo, +2 de armadura al jugador mientras esté puesto.

Opción A — vía `Slottable#getModifiers` (código, sobreescribiendo el default):

```java
@Override
public Multimap<Holder<Attribute>, AttributeModifier> getModifiers(ItemStack stack, SlotReference slot,
        LivingEntity entity, ResourceLocation slotIdentifier) {
    Multimap<Holder<Attribute>, AttributeModifier> map = Multimaps.newMultimap(Maps.newLinkedHashMap(), ArrayList::new);
    map.put(Attributes.ARMOR, new AttributeModifier(
            ResourceLocation.fromNamespaceAndPath("mymod", "my_ring_armor"), 2.0, AttributeModifier.Operation.ADD_VALUE));
    return map;
}
```

El default de `Slottable#getModifiers` ya toma automáticamente los modificadores nativos del `ItemStack` si el ítem implementa `Equipable` (vía `stack.forEachModifier(equipable.getEquipmentSlot(), ...)`), re-namespaceados por slot para no chocar entre instancias.

Opción B — vía data component en el propio `ItemStack`, sin tocar código, usando el componente `madnesscore:slot_attribute_modifiers`:

```java
ItemStack stack = new ItemStack(myItem);
stack.set(ModDataComponents.SLOT_ATTRIBUTE_MODIFIERS.get(),
    SlotAttributeModifiersComponent.builder()
        .add(Attributes.ARMOR, new AttributeModifier(id, 2.0, AttributeModifier.Operation.ADD_VALUE))
        .add(Attributes.ARMOR_TOUGHNESS, new AttributeModifier(id2, 1.0, AttributeModifier.Operation.ADD_VALUE), "hand/ring") // solo si está puesto en ESE slot exacto
        .build());
```

Si el `Entry.slot()` está vacío, el modificador aplica sin importar en qué slot esté puesto el ítem; si tiene un valor (`"grupo/nombre"`), solo aplica cuando está puesto exactamente en ese `SlotType`. Este componente es leído automáticamente por `SlotEquipLogic.getModifiers`, sumado a lo que devuelva `Slottable#getModifiers`.

## Condiciones de equipamiento — `Slottable`

Toda la lógica de "puede entrar / puede salir / qué pasa al equipar" vive en la interfaz `Slottable`. Un ítem la implementa directamente (extendiendo `SlotItem`, que ya la implementa) o registra una implementación separada:

```java
public class MyRingItem extends SlotItem { // ya implementa Slottable y se auto-registra
    public MyRingItem(Properties props) { super(props); }

    @Override
    public boolean canEquip(ItemStack stack, SlotReference slot, LivingEntity entity) {
        return entity.getHealth() > 5.0F; // ejemplo de restricción propia
    }
}
```

O, si tu ítem ya extiende otra cosa y no puede extender `SlotItem`:

```java
SlotsApi.registerSlottable(myItem, new Slottable() {
    @Override
    public void onEquip(ItemStack stack, SlotReference slot, LivingEntity entity) { /* ... */ }
});
```

Métodos disponibles en `Slottable` (todos con implementación default, podés sobreescribir solo los que necesites):

| Método | Cuándo se llama |
|---|---|
| `tick(stack, slot, entity)` | Cada tick mientras el ítem está puesto (server y client — ver [Client/Server](Slot-System-Client-Server)). |
| `onEquip` / `onUnequip` | Cuando el `ItemStack` puesto cambia de item o de vacío↔no-vacío. |
| `canEquip` | Valida si puede entrar (además de los `validator_predicates`). |
| `canUnequip` | Valida si puede salir. Default: bloquea si tiene `PREVENT_ARMOR_CHANGE` salvo creativo. |
| `canEquipFromUse` | Default `false`; existe la constante pero **no se encontró** ningún llamador real de este método en el código auditado — `UNVERIFIED`/probablemente reservado para uso futuro o de un addon. |
| `getEquipSound` | Sonido al equipar. Default: el de `Equipable` si aplica, o `ARMOR_EQUIP_GENERIC`. |
| `getModifiers` | Ver sección anterior. |
| `onBreak` | Efecto visual/sonoro al romperse (partículas + sonido `ITEM_BREAK`). Se dispara vía `SlotsApi.onSlotItemBroken`, enganchado a `EnchantmentHelper` cuando el ítem se "rompe" por un encantamiento tipo el de las botas de Frost Walker/daño de durabilidad dentro de un slot dinámico. |
| `getDropRule` | Ver [Known Limitations](Slot-System-Known-Limitations). |

## Eventos globales (no atados a un ítem concreto)

```java
SlotEquipCallback.EVENT.addListener((stack, slot, entity) -> { /* ... */ });
SlotUnequipCallback.EVENT.addListener((stack, slot, entity) -> { /* ... */ });
SlotDropCallback.EVENT.addListener((currentRule, stack, slot, entity) -> currentRule); // podés cambiar la regla
```

Estos disparan para **cualquier** ítem en **cualquier** slot, independientemente de qué `Slottable` tenga asignado. Útil para lógica transversal (logros, estadísticas, otros sistemas de MadnessCore como Skills) sin tener que registrar un `Slottable` por cada ítem.

Ver también: [Slot System — Creating Slots](Slot-System-Creating-Slots) · [Slot System — Accessing Slots](Slot-System-Accessing-Slots) · [Slot System — Known Limitations](Slot-System-Known-Limitations)
