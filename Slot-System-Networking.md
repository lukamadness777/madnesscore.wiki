# Slot System — Networking

MadnessCore **sí abstrae completamente** el networking del Slot System detrás de una API `common` — un addon nunca necesita registrar sus propios paquetes solo para leer/escribir contenido de slots ya existentes.

## Payloads existentes (todos en `dev.lukamadness.madnesscore.common.slots.network`)

| Payload | Dirección | Contenido | Disparado por |
|---|---|---|---|
| `SyncSlotComponentPayload(int entityId, CompoundTag data)` | S → C | NBT completo de `LivingEntitySlotComponent#writeToNbt` para una entidad | `SlotNetworking.syncToTrackers` / `sendFullSyncTo` |
| `SyncSlotDefinitionsPayload(CompoundTag data)` | S → C | Todas las definiciones de grupos/slots por `EntityType`, serializadas | `SlotNetworking.buildDefinitionsPayload`, en reload/join/datapack sync |
| `SlotBreakPayload(int entityId, String group, String slot, int index)` | S → C | Aviso de que un ítem se "rompió" estando en un slot (dispara `Slottable#onBreak` en cliente para partículas/sonido) | `SlotsApi.onSlotItemBroken` |
| `RequestSlotResyncPayload()` | C → S | Sin datos — pedido de resync completo | El cliente, cuando detecta desincronización de layout |

Todos usan `StreamCodec` estándar de 1.21.1 y se registran vía `PayloadTypeRegistry` (Fabric) / el sistema de registro de NeoForge — el addon **no** necesita tocar esto para consumir la API.

## Cómo el addon dispara sync manualmente (si hizo un cambio directo)

Si tu addon modifica un `SlotInventory` fuera del flujo normal (por ejemplo, otorgando un ítem por comando o evento propio) y necesitás forzar que el cliente se entere ya, no hace falta armar tu propio paquete:

```java
import dev.lukamadness.madnesscore.common.slots.network.SlotNetworking;

SlotNetworking.syncToTrackers(livingEntity); // sincroniza a todos los que están trackeando + a la propia entidad si es jugador
```

En el flujo normal esto **no es necesario**: `SlotTicker.tick` ya detecta el cambio de contenido y llama a `syncToTrackers` automáticamente cada tick para vos. Solo hace falta llamarlo manualmente si evitaste pasar por el ticker (por ejemplo, modificando el inventario en el mismo tick en que se envía un paquete distinto y necesitás garantizar el orden).

## Capa de transporte real (`Services.SLOT_NETWORK`)

La única pieza específica de loader es el **transporte** — cómo se manda un paquete ya construido (`ServerPlayNetworking.send` en Fabric vs `PacketDistributor` en NeoForge) — abstraída detrás de la interfaz de servicio `ISlotNetwork` (ver [Fabric / NeoForge](Slot-System-Fabric-NeoForge)). Un addon normal **no necesita implementarla ni llamarla directamente**; todo pasa por `SlotNetworking`, que ya delega ahí.

## No existe (marcado explícitamente)

- No hay una API pública para que un addon **defina su propio payload de slots** reutilizando el mismo canal — si tu addon necesita mandar datos propios relacionados con un slot (más allá del `ItemStack` y lo que ya cubre `SlotAttributeModifiersComponent`), tenés que registrar tu propio `CustomPacketPayload` igual que harías para cualquier otra feature de tu mod. `NO EXISTE` un "slot data extension payload" genérico.
- No hay delta/diff sync — cada sync de contenido manda el NBT **completo** del componente de esa entidad (todos los grupos, todos los slots), no solo el slot que cambió. `Potential API improvement: un payload de sync por-slot en vez de por-componente-completo reduciría tráfico en entidades con muchos slots.`

Ver también: [Slot System — Client / Server](Slot-System-Client-Server) · [Slot System — Fabric / NeoForge](Slot-System-Fabric-NeoForge)
