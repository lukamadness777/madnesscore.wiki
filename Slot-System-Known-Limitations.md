# Slot System — Known Limitations

Respuestas verificadas directamente contra el código actual. Donde no se pudo confirmar con certeza, se marca `UNVERIFIED`.

| Pregunta | Respuesta |
|---|---|
| ¿Los slots pueden crearse dinámicamente (en runtime, sin datapack)? | **NO EXISTE** un método Java público de registro de slots. Solo vía datapack (`slots/`, `slot_assignments/`), recargable con `/reload` o al reconectar. |
| ¿Se pueden eliminar slots? | Solo quitando/cambiando la definición del datapack y recargando. `LivingEntitySlotComponent#update()` maneja correctamente la desaparición de un slot: los ítems que quedaban ahí se devuelven al inventario del jugador o se tiran al mundo, no se destruyen. No hay una API de "eliminar este slot ahora" en runtime. |
| ¿Se pueden modificar después del registro (ícono, predicados, etc.)? | No en runtime vía código. Sí volviendo a cargar el datapack (`replace`/merge de campos, ver [Creating Slots](Slot-System-Creating-Slots)). |
| ¿Se pueden ocultar? | **NO EXISTE** ningún campo o método de "visibilidad" de un `SlotType`/`SlotGroup` en el código auditado. |
| ¿Se pueden ordenar? | Sí — `order` en `SlotGroup` y en `SlotType`, ambos configurables por datapack. |
| ¿Se puede cambiar su ícono? | Sí, vía datapack (`icon`). No hay setter en runtime — `SlotType` es inmutable una vez construido. |
| ¿Se pueden crear slots por jugador (instancia individual, no por tipo de entidad)? | No como definición base — las asignaciones son por `EntityType`/tag, iguales para todas las instancias de ese tipo. **Sí** es posible variar el **tamaño** de un slot por instancia concreta, en runtime, vía `SlotComponent#addTemporaryModifiers`/`addPersistentModifiers` sobre el atributo sintético del slot (ver [Slot Properties](Slot-System-Properties-Restrictions)) — eso es "por entidad", no "por tipo de entidad". |
| ¿Se pueden crear slots para cualquier `LivingEntity`? | Sí, confirmado. El attachment (`ISlotAttachment`) no está limitado a `Player` en ninguno de los dos loaders — funciona sobre `LivingEntity` en general. Las asignaciones (`slot_assignments`) aceptan cualquier `EntityType` o tag de entidad. |
| ¿Hay soporte para stacks (más de un ítem por índice de slot)? | `SlotInventory` implementa `Container` estándar, así que técnicamente un índice puede contener un `ItemStack` con `count > 1`. No se encontró ninguna lógica que fuerce `count = 1`. Dicho esto, toda la lógica de equip/unequip/modificadores (`SlotEquipLogic`, `SlotTicker`) está pensada semánticamente para "un ítem equipado por índice" (compara por `ItemStack.matches`/`getItem()`, no por conteo) — usar stacks de más de 1 en un slot de equipamiento no está probado ni es el uso previsto. `UNVERIFIED` si el comportamiento con `count > 1` es correcto end-to-end. |
| ¿Hay soporte para stacks parciales (mover solo parte de un stack)? | Depende del comportamiento estándar de `Container`/la UI de inventario de Minecraft, no de lógica propia del Slot System. No se encontró código que lo bloquee ni que lo soporte explícitamente. `UNVERIFIED`. |
| ¿Hay sincronización automática? | Sí, extensamente — ver tabla completa en [Client/Server](Slot-System-Client-Server). Cubre cambio de contenido, muerte, empezar a trackear, reload de datapacks, join, y un mecanismo de auto-detección de desync desde el cliente con resync pedido al servidor. |
| ¿Qué sucede después de morir? | `SlotDeathHandler.dropOnDeath`: por cada ítem equipado se resuelve un `DropRule` (con prioridad: `Slottable#getDropRule` → `SlotDropCallback.EVENT` puede sobreescribirlo → si sigue en `DEFAULT`, cae al `drop_rule` del `SlotType` → si sigue en `DEFAULT`, se decide por `keepInventory` (si es jugador), el encantamiento `PREVENT_EQUIPMENT_DROP`, o `DROP` por defecto). `DROP` tira el ítem al mundo (o `Player#drop` si es jugador); `DESTROY` lo borra; `KEEP` lo deja puesto. Si el slot estaba espejado con armadura vanilla y el resultado es `DROP`/`DESTROY`, también se limpia el `EquipmentSlot` vanilla real. |
| ¿Qué sucede al cambiar de dimensión? | Se marca un resync pendiente (`SlotRespawnHandler.markPendingDimensionResync`) que se resuelve la próxima vez que el paquete de contenedor del cliente pide más slots de los que tiene disponibles en su menú actual, o al reabrir el listener de paquetes — ver [Client/Server](Slot-System-Client-Server). El contenido en sí (los `ItemStack`) **no se pierde** — vive en el componente NBT de la entidad, que persiste al cambiar de dimensión igual que cualquier otro dato de la entidad. |
| ¿Qué sucede al desconectarse? | No se encontró lógica especial de "on disconnect" para el Slot System más allá de lo estándar: el componente se serializa a NBT junto con el resto de la entidad al guardarse (comportamiento normal de guardado de Minecraft, no un hook propio de desconexión). |
| ¿Cómo se serializa el contenido? | `LivingEntitySlotComponent#writeToNbt`/`readFromNbt`: un `CompoundTag` por grupo, con un `CompoundTag` por slot dentro, cada uno con `"Items"` (vía `ContainerHelper.saveAllItems`/`loadAllItems`) y `"Metadata"` (vía `SlotInventory#toTag`/`fromTag`, que **actualmente están vacíos por defecto** — no guardan nada salvo que una subclase de `SlotInventory` los sobreescriba, cosa que no se encontró en ningún lugar del código auditado). Si al cargar un slot ya no existe (el addon lo quitó), los ítems ahí guardados se tiran al mundo en vez de perderse. |
| ¿Qué sucede si un addon desaparece de una configuración existente (se desinstala el mod que definía el slot)? | Mismo camino que "eliminar un slot": al cargar, si el grupo/slot ya no está en la definición activa, `LivingEntitySlotComponent#update()` (llamado desde el constructor y cuando se refrescan definiciones) detecta que ese slot ya no existe en el nuevo estado y **devuelve los ítems** (al inventario si es jugador, o al mundo) en vez de perderlos silenciosamente. Los datos NBT viejos del slot desaparecido, si el mundo no vuelve a pasar por ese camino de update antes de leer, se recuperan igual desde `readFromNbt` (que también hace drop de lo que no tenga un `SlotInventory` correspondiente). |

## Otras limitaciones observadas (no pedidas explícitamente, pero relevantes)

- **No hay una API pública de registro de slots en código** (ver primera fila) — esto es probablemente la limitación más importante para un addon que quiera generar slots dinámicamente por lógica de mod (ej. "un slot nuevo por cada nivel de una skill"). Hoy eso solo se puede lograr indirectamente creciendo el `amount` de un slot ya existente vía modificadores de atributo, no creando un `SlotType` nuevo en runtime.
- **El `slotId` de `SlotGroup` también puede anclar el grupo a la posición de un slot existente del menú** cuando contiene un índice válido distinto de `-1`. Los valores 5/6/7/8, combinados con `mirror_vanilla_equipment: true`, además permiten el espejo de los cuatro slots de armadura vanilla.
- **La sincronización de contenido es por componente completo**, no por slot individual (ver [Networking](Slot-System-Networking)).
- **`canEquipFromUse` en `Slottable` no tiene ningún llamador encontrado** en el código auditado — existe la API pero no está conectada a ningún flujo real todavía. `UNVERIFIED`/posible resto de un mecanismo incompleto.

```text
Potential API improvement:
Exponer un método público de tipo `SlotsApi.registerRuntimeSlot(...)` (o similar) para que addons puedan
declarar slots sin depender de un archivo de datapack, útil para slots generados proceduralmente.
```

```text
Potential API improvement:
Sync de contenido por slot individual en vez de por componente completo, para reducir tráfico en
entidades con muchos slots.
```

Ver también: [Slot System — Overview](Slot-System-Overview)
