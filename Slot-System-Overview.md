# Slot System — Overview

El **Slot System** es la API de MadnessCore para dar a cualquier `LivingEntity` (no solo jugadores) inventarios de equipamiento adicionales, definidos por datapack y sincronizados automáticamente entre servidor y cliente.

Reemplaza lo que en otros mods conocerías como "trinket slots" o "accessory slots" (Trinkets, Accessories, Curios), pero **la implementación real de MadnessCore es la que manda** en esta documentación — no se asume compatibilidad de comportamiento con esos mods.

> Todo lo documentado aquí corresponde a clases y métodos que existen realmente en el código de MadnessCore (paquete `dev.lukamadness.madnesscore.common.api.slots` y soporte en `common.slots`). Nada es hipotético.

## Conceptos fundamentales

| Concepto | Clase | Qué es |
|---|---|---|
| Grupo de slots | [`SlotGroup`](Slot-System-Creating-Slots) | Un conjunto de slots relacionados (ej. `head`, `chest`, `hand`). Tiene un `slotId` numérico y un `order`. |
| Tipo de slot | `SlotType` | Un slot concreto dentro de un grupo (ej. `head/hat`). Define tamaño, ícono, predicados, drop rule. |
| Referencia de slot | `SlotReference` | Un par `(SlotInventory, index)` — identifica una posición concreta ya resuelta para una entidad. |
| Inventario de slot | `SlotInventory` | El `Container` vanilla real que contiene los `ItemStack` de un `SlotType`, para una entidad concreta. |
| Componente de slots | `SlotComponent` / `LivingEntitySlotComponent` | Contenedor de **todos** los grupos/inventarios de slots de una entidad concreta. Es lo que "attachea" MadnessCore a cada `LivingEntity`. |
| `Slottable` | `Slottable` | Interfaz que define el comportamiento (equip/unequip/tick/modifiers/drop) de un ítem cuando está puesto en un slot. |

### Cómo se relacionan con la entidad

1. Un **grupo** (`SlotGroup`) agrupa uno o más **tipos de slot** (`SlotType`), definidos en datapack bajo `data/<namespace>/slots/<grupo>/`.
2. Un archivo de **asignación** (`data/<namespace>/slot_assignments/*.json`) decide qué `EntityType` (o tag de entidades) recibe qué combinación `grupo/slot`.
3. En runtime, cada `LivingEntity` que MadnessCore reconoce tiene un `LivingEntitySlotComponent` — creado siempre de forma perezosa (`getOrCreate`), nunca `null`. Este componente contiene, por cada grupo/slot asignado a su `EntityType`, un `SlotInventory` real con sus `ItemStack`.
4. Cuando pones un ítem en un slot, ese ítem (si implementa `Slottable`, directamente o vía `SlotsApi.registerSlottable`) recibe callbacks de equip/unequip/tick, puede aportar modificadores de atributos, y participa en las reglas de drop al morir.

### Diferencia entre slot ID, slot type y slot group — ¿existen realmente?

- **`SlotGroup`** existe y tiene un **`slotId` entero** (no confundir con "índice del `ItemStack`"). Para los 4 grupos de armadura vanilla, `slotId` 5/6/7/8 se usa por `VanillaEquipmentMirror` para mapear el grupo al `EquipmentSlot` correspondiente (`HEAD`, `CHEST`, `LEGS`, `FEET`). Además, al construir el menú, cualquier `slotId` válido distinto de `-1` puede anclar el grupo a la posición de un slot existente del menú.
- **`SlotType`** es lo que normalmente llamarías "un slot" (ej. `head/hat`). Su identificador textual es `getId()` → `"<group>/<name>"`.
- No existe un concepto separado de "slot ID" numérico por slot individual — el índice dentro de un `SlotType` (cuando `amount > 1`) es simplemente un `int index` de `SlotInventory`, combinado en `SlotReference`.

## Qué te da MadnessCore frente a implementar tu propio inventario

Si implementaras esto vos mismo con un `Container` cualquiera, tendrías que resolver a mano:

- Persistencia en NBT al guardar/cargar la entidad (`LivingEntitySlotComponent#readFromNbt` / `writeToNbt`).
- Sincronización servidor → cliente (payloads `SyncSlotComponentPayload` / `SyncSlotDefinitionsPayload`, re-sync en join, cambio de dimensión, tracking).
- Reglas de drop al morir respetando `keepInventory`, encantamientos de vanilla (`PREVENT_EQUIPMENT_DROP`, `PREVENT_ARMOR_CHANGE`) y tu propia lógica (`DropRule`, `SlotDropCallback`).
- Modificadores de atributos que se activan/desactivan solos al equipar/desequipar (`Slottable#getModifiers`, `SlotTicker`).
- Definición completamente data-driven (sin tocar código Java) vía datapacks, con soporte multiloader (Fabric/NeoForge) sin escribir nada específico de loader.
- Un mecanismo opcional de "espejo" con los slots de armadura vanilla reales (`mirror_vanilla_equipment`), para que un slot de MadnessCore pueda ser, a todos los efectos, el mismo slot de armadura vanilla.

Ver también:

- [Slot System — Creating Slots](Slot-System-Creating-Slots)
- [Slot System — Accessing Slots](Slot-System-Accessing-Slots)
- [Slot System — Slot Properties / Restrictions](Slot-System-Properties-Restrictions)
- [Slot System — Client / Server](Slot-System-Client-Server)
- [Slot System — Networking](Slot-System-Networking)
- [Slot System — Fabric / NeoForge](Slot-System-Fabric-NeoForge)
- [Slot System — Examples](Slot-System-Examples)
- [Slot System — Known Limitations](Slot-System-Known-Limitations)
