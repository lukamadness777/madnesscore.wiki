# Slot System — Fabric / NeoForge

**Regla general confirmada por el código:** toda la API pública (`SlotsApi`, `SlotComponent`, `SlotInventory`, `SlotType`, `SlotGroup`, `Slottable`, `SlotItem`, `SlotAttributes`, los eventos, el data component `SLOT_ATTRIBUTE_MODIFIERS`, `SlotRendererRegistry`) vive en `common` y es **idéntica en Fabric y NeoForge**. Un addon multiloader nunca necesita `if (isFabric()) ... else ...` para usar el Slot System — se programa una sola vez contra `common`.

## Qué es realmente distinto por loader (y por qué)

Todo lo específico de loader está detrás del patrón de servicios (`Services.SLOT_ATTACHMENT`, `Services.SLOT_NETWORK`), cargado vía `META-INF/services` en cada módulo (`fabric`/`neoforge`) y resuelto en runtime a través de `dev.lukamadness.madnesscore.common.platform.Services`. Un addon **no implementa esto** — ya está resuelto por MadnessCore — pero entender qué hace cada lado ayuda a saber qué esperar:

| Pieza | Fabric | NeoForge | Por qué difieren |
|---|---|---|---|
| **Cómo se "adjunta" el componente a la entidad** | Mixin (`MixinLivingEntitySlots`) que agrega un campo `LivingEntitySlotComponent` directo a `LivingEntity`, vía la interfaz `SlotComponentHolder`. | `AttachmentType<LivingEntitySlotComponent>` nativo de NeoForge (`SlotAttachments.SLOT_COMPONENT`), con su propio `IAttachmentSerializer`. | Fabric no tiene un sistema de "data attachments" nativo equivalente al de NeoForge; MadnessCore usa mixin para lograr el mismo resultado. |
| **Tick de la entidad** | Mixin `@Inject` en `LivingEntity#tick` (TAIL) que llama a `SlotTicker.tick`. | Evento `EntityTickEvent.Post` (`SlotEventListener.onEntityTick`). | NeoForge expone un evento de bus para esto; Fabric no, así que se usa mixin. |
| **Drop al morir** | Mixin `@Inject` en `LivingEntity#dropAllDeathLoot`. | Evento `LivingDeathEvent` (`SlotEventListener.onLivingDeath`). | Idem — NeoForge tiene evento, Fabric usa mixin. |
| **Persistencia NBT** | Mixin en `addAdditionalSaveData`/`readAdditionalSaveData`. | Serializador propio del `AttachmentType` (`SlotAttachments.SERIALIZER`). | El sistema de attachment de NeoForge ya incluye persistencia; en Fabric se agrega por mixin. |
| **Respawn / clon de jugador** | Registrado en `MadnessCoreFabric` (evento de Fabric API para clone). | Evento `PlayerEvent.Clone` (`SlotEventListener.onPlayerClone`). | Ambos existen en sus respectivos ecosistemas de eventos; solo cambia la API de suscripción. |
| **Empezar a trackear una entidad** | Registrado en `MadnessCoreFabric` (evento equivalente de Fabric API). | `PlayerEvent.StartTracking` (`SlotEventListener.onStartTracking`). | Idem. |
| **Reload de datapacks / sync al conectar** | Registro de los `ReloadListener` vía Fabric API + hook de sync propio. | `AddReloadListenerEvent` + `OnDatapackSyncEvent` (`SlotEventListener`). | Idem. |
| **Transporte de red** | `FabricSlotNetworking` (Fabric Networking API: `ServerPlayNetworking`, `PayloadTypeRegistry`). | `SlotNetworkRegistration`/`NeoForgeSlotNetwork` (sistema de red nativo de NeoForge, `PacketDistributor`). | Cada loader tiene su propia API de networking de bajo nivel; el payload en sí (`SyncSlotComponentPayload`, etc.) es común. |

## Lo único verdaderamente "extra" en Fabric

El único punto donde Fabric necesita una pieza adicional que NeoForge no necesita es la interfaz `SlotComponentHolder` (el "hook" que el mixin implementa sobre `LivingEntity` para poder guardar el campo). Esto es puramente interno a la implementación de `FabricSlotAttachment` — un addon no interactúa con `SlotComponentHolder` directamente, solo con `SlotsApi.getSlotComponent(entity)`.

## Registro del data component `SLOT_ATTRIBUTE_MODIFIERS`

También pasa por el `common` (`ModDataComponents`, vía `RegistryHelperLoader`), así que definir modificadores de atributos por slot en un `ItemStack` (ver [Slot Properties](Slot-System-Properties-Restrictions)) funciona igual en ambos loaders sin código adicional.

## Conclusión práctica para addons

Si tu addon **solo** usa `SlotsApi`, `SlotComponent`, `SlotInventory`, `Slottable`/`SlotItem`, los eventos (`SlotEquipCallback`/`SlotUnequipCallback`/`SlotDropCallback`), `SlotAttributeModifiersComponent` y `SlotRendererRegistry` — que es todo lo que necesita un addon típico — **no hay ninguna diferencia de código entre Fabric y NeoForge**. Las diferencias de esta página solo importan si estuvieras reimplementando el propio Slot System, no si lo estás consumiendo.

Ver también: [Slot System — Client / Server](Slot-System-Client-Server) · [Slot System — Networking](Slot-System-Networking)
