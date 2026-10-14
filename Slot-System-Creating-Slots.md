# Slot System — Creating Slots

> **Importante:** no existe un método Java público como `SlotsApi.registerSlot(...)`. Registrar slots **es 100% data-driven** — se hace con archivos JSON de datapack. `SlotGroup.Builder` y el constructor de `SlotType` son públicos, pero solo los usan internamente los `ReloadListener` de MadnessCore al parsear esos JSON; no hay un punto de entrada Java para que un addon los invoque directamente en runtime.

Si tu addon necesita un slot nuevo, tu mod debe traer sus propios datapacks (en `src/main/resources/data/<tu_namespace>/slots/...` y `.../slot_assignments/...`), igual que cualquier datapack de MadnessCore.

## 1. Definir un grupo

Archivo: `data/<namespace>/slots/<grupo>/group.json`

```json
{
  "slot_id": 45,
  "order": -1024
}
```

| Campo | Tipo | Default | Notas |
|---|---|---|---|
| `slot_id` | int | `-1` | Solo tiene efecto especial si vale `5`, `6`, `7` u `8` **y** algún slot del grupo tiene `mirror_vanilla_equipment: true` (mapea a `HEAD`/`CHEST`/`LEGS`/`FEET` vanilla). Para grupos propios sin espejo vanilla, puede quedar en su default o cualquier valor propio — no se verificó ningún otro uso del valor. |
| `order` | int | `0` | Orden de despliegue del grupo en la UI; MadnessCore ordena los grupos por este valor al construir el menú. |

Ejemplo real del propio MadnessCore (`slots/offhand/group.json`):

```json
{
  "slot_id": 45
}
```

## 2. Definir uno o más slots dentro del grupo

Archivo: `data/<namespace>/slots/<grupo>/<nombre_slot>.json`

```json
{
  "icon": "madnesscore:gui/slots/slots/belt",
  "order": -1024,
  "amount": 1,
  "quick_move_predicates": ["madnesscore:tag"],
  "validator_predicates": ["madnesscore:tag"],
  "tooltip_predicates": ["madnesscore:tag"],
  "drop_rule": "DEFAULT",
  "mirror_vanilla_equipment": false,
  "replace": false
}
```

| Campo | Tipo | Default | Descripción |
|---|---|---|---|
| `icon` | string (id de textura, sin `.png` ni `textures/`) | `"<mod>:missing"` | Se resuelve internamente a `textures/<path>.png`. |
| `order` | int | `0` | Orden visual del slot dentro del grupo. |
| `amount` | int | `1` | Cuántos `ItemStack` tiene ese `SlotType` (ver [Slot Properties](Slot-System-Properties-Restrictions) sobre cómo crece dinámicamente). |
| `quick_move_predicates` | array de IDs de predicado | `["madnesscore:all"]` | Qué predicados deciden el *quick move* (shift-click). |
| `validator_predicates` | array de IDs de predicado | `["madnesscore:tag"]` | Qué predicados deciden si un ítem puede **entrar** al slot. |
| `tooltip_predicates` | array de IDs de predicado | `["madnesscore:all"]` | Qué predicados deciden si se muestra el ítem en el tooltip de "acepta esto". |
| `drop_rule` | string (`KEEP`/`DROP`/`DESTROY`/`DEFAULT`) | `"DEFAULT"` | Ver [Known Limitations](Slot-System-Known-Limitations) y `DropRule`. |
| `mirror_vanilla_equipment` | boolean | `false` | Ver sección de espejo vanilla más abajo. |
| `menu_last` | boolean | `false` | Si `true`, los slots de este tipo se insertan al final del rango de slots del menú, aunque mantienen la posición visual calculada para el grupo. |
| `replace` | boolean | `false` | Si `true`, el JSON reemplaza (en vez de fusionar/mergear) el estado acumulado de ese slot cuando hay varios datapacks aportando al mismo archivo. |

Sobre los predicados por defecto: si dejás `validator_predicates` vacío, MadnessCore usa `madnesscore:tag`, que exige que el ítem tenga el tag `#<namespace>:<group>/<name>` (o `#<namespace>:all`) — ver [Slot Properties / Restrictions](Slot-System-Properties-Restrictions).

Ejemplo real (`slots/head/hat.json`):

```json
{
  "icon": "madnesscore:gui/slots/slots/hat_mirrored",
  "order": -1024,
  "mirror_vanilla_equipment": false
}
```

## 3. Asignar el grupo/slot a las entidades que lo tendrán

Archivo: `data/<namespace>/slot_assignments/<lo que quieras>.json`

```json
{
  "replace": false,
  "entities": [
    "minecraft:player",
    "#minecraft:skeletons"
  ],
  "slots": [
    "head/hat",
    "chest/necklace"
  ]
}
```

- `entities` acepta IDs de `EntityType` (`minecraft:player`) o tags de entidad con `#` (`#minecraft:skeletons`).
- `slots` es una lista de strings `"<grupo>/<slot>"` que deben existir (definidos en el paso 2). Si el grupo no existe todavía cuando se resuelve, esa entrada simplemente se ignora (no crashea).
- `replace: true` limpia las asignaciones previas para esas entidades antes de agregar las nuevas; por defecto se fusiona.

Ejemplo real, del propio MadnessCore, dando 12 slots al jugador (`slot_assignments/assignments.json`):

```json
{
  "entities": ["minecraft:player"],
  "slots": [
    "hand/glove", "hand/ring", "offhand/glove", "offhand/ring",
    "head/hat", "head/face",
    "chest/necklace", "chest/back", "chest/cape",
    "legs/belt",
    "feet/aglet", "feet/shoes"
  ]
}
```

Esto funciona igual para **cualquier `LivingEntity`**, no solo jugadores — el sistema de attachment no está limitado a `Player` (ver [Fabric/NeoForge](Slot-System-Fabric-NeoForge)).

## Recarga

Ambos listeners (`SlotGroupReloadListener` y `EntitySlotReloadListener`) son `SimplePreparableReloadListener` normales — responden a `/reload` y a la sincronización de datapacks al conectar un jugador, igual que cualquier otro dato de Minecraft. No hace falta que el addon haga nada especial para que sus slots se registren; solo tiene que estar en la carpeta `data/` correcta.

## Espejo con slots de armadura vanilla (`mirror_vanilla_equipment`)

Si marcás `mirror_vanilla_equipment: true` en un `SlotType` **cuyo grupo tiene `slot_id` 5/6/7/8**, ese slot de MadnessCore pasa a comportarse, a ojos de vanilla y de otros mods, como el `EquipmentSlot` real correspondiente:

- `LivingEntity#getItemBySlot` devuelve el ítem puesto en tu slot de MadnessCore si el slot vanilla está vacío.
- No se puede equipar directamente en el slot vanilla real (inventario, comandos, dispensadores) mientras el espejo de MadnessCore tenga algo puesto.
- Al morir, si el drop rule termina en `DROP`/`DESTROY`, también se limpia el `EquipmentSlot` vanilla correspondiente.
- Los encantamientos que aplican a "armadura" (`EquipmentSlotGroup.ARMOR`/`ANY`) también corren sobre el ítem en tu slot espejado.

Esto es exactamente lo que usa el propio MadnessCore. Verificado en los JSON reales del mod:

| Slot | Grupo (`slot_id`) | `mirror_vanilla_equipment` |
|---|---|---|
| `head/hat` | `head` (5) | `true` |
| `chest/back` | `chest` (6) | `true` |
| `feet/shoes` | `feet` (8) | `true` |

Es decir: el sombrero (`head/hat`) es, a todos los efectos, el casco vanilla del jugador; la espalda (`chest/back`) es el pechera vanilla; y el calzado (`feet/shoes`) son las botas vanilla. El resto de los slots definidos por MadnessCore (anillos, guantes, cinturón, cara, collar, capa, agujeta) **no** espejan nada vanilla — son inventario adicional puro.

Ver también: [Slot System — Overview](Slot-System-Overview) · [Slot System — Accessing Slots](Slot-System-Accessing-Slots)
