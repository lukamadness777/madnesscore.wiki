# Slot System — Client / Server

## Qué corre en cada lado

- **Definiciones** (qué grupos/slots existen y a qué entidades están asignados) se cargan en ambos lados por separado, con loaders independientes: `SlotsApi.getServerGroupLoader()`/`getServerEntityLoader()` en servidor, `getClientGroupLoader()`/`getClientEntityLoader()` en cliente. El cliente **no** parsea los datapacks del servidor directamente para esto — recibe las definiciones ya resueltas por red (`SyncSlotDefinitionsPayload`, ver [Networking](Slot-System-Networking)) y las guarda en su propio loader de cliente.
- **Contenido** (qué `ItemStack` hay puesto en cada slot, de cada entidad) es autoritativo en el servidor. El servidor lo escribe/lee directamente sobre `SlotInventory`/`LivingEntitySlotComponent`; el cliente solo lo recibe por sync (`SyncSlotComponentPayload`) y lo aplica con `component.readFromNbt(...)`.
- **Lógica de equip/unequip/tick** (`SlotTicker.tick`, disparado cada tick de la entidad, en ambos lados) corre tanto en cliente como en servidor — el propio `SlotTicker` chequea `entity.level().isClientSide()` antes de aplicar modificadores de atributos, reproducir sonidos con autoridad, o llamar a `SlotNetworking.syncToTrackers` (todo eso solo pasa server-side). `Slottable#tick`, en cambio, **se llama en ambos lados** sin distinción — si tu `tick()` hace algo que solo debería pasar una vez, tenés que chequear `entity.level().isClientSide()` vos mismo dentro de tu propio `Slottable`.
- **Renderizado** de lo que hay puesto en un slot (para que se vea sobre el modelo de la entidad) es 100% cliente, vía `SlotRendererRegistry`/`SlotFeatureRenderer` (ver abajo).

## Cuándo se sincroniza automáticamente

MadnessCore sincroniza el contenido servidor → cliente en estos casos, sin que el addon tenga que hacer nada:

| Momento | Qué se envía | Disparador |
|---|---|---|
| El contenido de un slot cambia (equip/unequip real) | `SyncSlotComponentPayload` (todo el NBT del componente) | `SlotTicker.tick`, a `sendToTrackingAndSelf` (la propia entidad + todos los que la están "tracking"). |
| Muere la entidad y hay drop/destroy | Idem, vía `SlotDeathHandler` | Al morir. |
| Un jugador empieza a "trackear" a otra entidad (entra en rango de visión) | `SyncSlotComponentPayload` de esa entidad | Evento `StartTracking` (NeoForge) / equivalente Fabric. |
| Cambian las **definiciones** (reload de datapacks, o el jugador se conecta) | `SyncSlotDefinitionsPayload` | `AddReloadListenerEvent`/`OnDatapackSyncEvent` (NeoForge) — ver [Networking](Slot-System-Networking) para el detalle exacto. |
| El cliente detecta que su layout local de slots ya no coincide con el del servidor (paquete de contenedor fuera de rango) | El cliente pide un resync (`RequestSlotResyncPayload`) y el servidor responde con definiciones + contenido completo | `SlotRespawnHandler.handleClientResyncRequest`, con **rate-limit de 1 segundo por jugador** para no floodear si el desync persiste. |
| El jugador respawnea o cambia de dimensión | Resync completo pendiente, resuelto la próxima vez que el cliente pide más slots de los que tiene en su menú actual (o al reconectar el listener del paquete) | `SlotRespawnHandler.markPendingDimensionResync` / `resolvePendingDimensionResync`, enganchado en `MixinServerGamePacketListenerImpl`. |

## Qué NO se sincroniza solo, y qué tiene que iniciar el addon

- Si el addon otorga tamaño extra a un slot vía `addTemporaryModifiers`/`addPersistentModifiers` (ver [Properties](Slot-System-Properties-Restrictions)), ese cambio de tamaño **sí** se refleja en el siguiente sync automático (porque pasa por `SlotInventory.markUpdate` → `trackingUpdates` → el ciclo normal de `SlotTicker`), pero el addon es responsable de **volver a aplicar el modificador** cuando corresponda (no persiste solo entre reinicios/reloads si no está atado a un ítem equipado).
- Cualquier estado propio que tu `Slottable` quiera guardar (más allá de lo que ya guarda `SlotInventory#toTag`/`fromTag`, que **por defecto no guardan nada** — ver [Known Limitations](Slot-System-Known-Limitations)) es responsabilidad tuya de sincronizar con tu propio payload si lo necesitás en cliente.

## Qué pasa si un addon modifica un slot desde el lado incorrecto

- **Desde el cliente:** modificar directamente un `SlotInventory` en el cliente (ej. `setItem` fuera del flujo normal de la UI) no tiene ningún efecto autoritativo — el servidor nunca lo ve, y el próximo sync desde el servidor lo va a pisar. No hay ninguna validación explícita que lo "bloquee"; simplemente es un cambio efímero e inconsistente que se corrige solo en el próximo paquete de sync.
- **Desde el servidor sin pasar por `SlotEquipLogic.canInsert`:** funciona (`setItem` es un método público de `Container`), pero te salteás toda la validación de predicados/`Slottable#canEquip`/exclusividad con espejo vanilla. Es **posible** hacerlo (no hay una guarda que lo impida a nivel de `SlotInventory`), pero **no es el camino soportado** — la UI y `SlotItem.equipItem` siempre pasan por `canInsert` primero.

## Renderizado (cliente)

Para que un ítem puesto en un slot se dibuje sobre el modelo de la entidad (algo que vanilla no hace solo, salvo que espejes armadura vanilla), un addon registra un `SlotRenderer`:

```java
// client-side init
SlotRendererRegistry.registerRenderer(myRingItem, new SlotRenderer<LivingEntity>() {
    @Override
    public void render(ItemStack stack, SlotReference slotReference, EntityModel<LivingEntity> contextModel,
                        PoseStack poseStack, MultiBufferSource bufferSource, int packedLight, LivingEntity entity,
                        float limbSwing, float limbSwingAmount, float partialTick, float ageInTicks,
                        float netHeadYaw, float headPitch) {
        SlotRenderer.translateToHand(HumanoidArm.RIGHT, contextModel, poseStack);
        // renderizar tu modelo/ítem acá
    }
});
```

`SlotFeatureRenderer` (un `RenderLayer` que se agrega a cada entidad relevante) recorre `component.getAllEquipped()` en cada frame y llama al `SlotRenderer` registrado para el `Item` correspondiente, si existe. Si no registrás un renderer para tu ítem, simplemente no se dibuja nada extra (no crashea, no usa un render genérico).

MadnessCore ya registra `VanillaArmorSlotRenderer` (que reutiliza los modelos/texturas de armadura vanilla estándar) para los **24 ítems de armadura vanilla** (cuero/cota/hierro/oro/diamante/netherite/turtle × casco/pechera/pantalón/botas), vía `VanillaArmorSlotRendererInit.register()`. Este registro es **por `Item` concreto, no automático "para cualquier slot espejado"**: si tu addon crea su propio ítem de armadura (aunque lo pongas en un slot con `mirror_vanilla_equipment: true`), tenés que registrar tu propio `SlotRenderer` para ese `Item` igual que en el ejemplo anterior — MadnessCore no infiere un render de armadura genérico a partir de que el ítem implemente `ArmorItem`/`Equipable`.

Ver también: [Slot System — Networking](Slot-System-Networking) · [Slot System — Fabric / NeoForge](Slot-System-Fabric-NeoForge)
