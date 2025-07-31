# **Referencia de Eventos de Systemall**

Este documento detalla todos los eventos disponibles en la librería **Systemall**, los parámetros que reciben y el contexto (self) en el que se ejecutan.

## **Eventos de `PartyEntity`**

Estos eventos se definen en la plantilla de una entidad y se ejecutan en la **instancia de la entidad** (`PartyEntity`).

| Evento | Parámetros | Descripción |
| :---- | :---- | :---- |
| event_on_level_up | (entity) | Se ejecuta al final del método `.LevelUp(...)`, después de que todas las estadísticas han sido recalculadas. |
| event_on_level_check | (entity, levels_to_add) | Se ejecuta al inicio de `.LevelUp(...)` para validar si la entidad puede subir de nivel. Debe devolver true o false. |
| event_on_action_select | (entity, battle_context) | Se ejecuta para que la IA decida una acción. Debe devolver una instancia de `WateAction`. |
| event_on_equip | (entity, slot_instance, result) | Se ejecuta después de que un objeto es equipado en **cualquier** slot de la entidad. |
| event_on_desequip | (entity, slot_instance, result) | Se ejecuta después de que un objeto es desequipado de **cualquier** slot de la entidad. |

## **Eventos de `MallStat` (Estadísticas)**

Estos eventos se definen en la plantilla de una estadística y se ejecutan en la **instancia de la estadística** (`EntityStatInstance`) dentro de una entidad. El contexto (self) dentro de la función es la `PartyEntity` dueña.

| Evento | Parámetros | Descripción |
| :---- | :---- | :---- |
| event_on_start | (stat_instance) | Se ejecuta una vez cuando la instancia de la estadística es creada para una entidad. |
| event_on_update | (stat_instance) | Se ejecuta en cada llamada a `.RecalculateStats()`, después de que se ha calculado el `peak_value`. |
| event_on_level_up | (stat_instance) | Se ejecuta para calcular el `peak_value` de la estadística. Debe devolver el nuevo valor. |
| event_on_level_check | (stat_instance) | (Para stats con `is_standalone_level`) Se ejecuta para comprobar si la estadística puede subir de nivel. Debe devolver true o false. |
| event_on_equip | (stat_instance, slot_instance) | Se ejecuta en todas las estadísticas de una entidad cuando un objeto es equipado en cualquier slot. |
| event_on_desequip | (stat_instance, slot_instance) | Se ejecuta en todas las estadísticas de una entidad cuando un objeto es desequipado de cualquier slot. |
| event_on_turn_start | (stat_instance) | Se ejecuta al inicio del turno de la entidad. |
| event_on_turn_end | (stat_instance) | Se ejecuta al final del turno de la entidad. |
| event_on_turn_update | (stat_instance) | Se ejecuta en cada actualización de turno del `WateManager`. |

## **Eventos de `MallSlot` (Slots de Equipo)**

Estos eventos se definen en la plantilla de un slot y se ejecutan en la **instancia del slot** (`EntitySlotInstance`) dentro de una entidad. El contexto (self) dentro de la función es la `PartyEntity` dueña.

| Evento | Parámetros | Descripción |
| :---- | :---- | :---- |
| event_on_start | (slot_instance) | Se ejecuta una vez cuando la instancia del slot es creada para una entidad. |
| event_can_equip | (slot_instance, item_template) | Valida si un objeto se puede equipar. Debe devolver true o false. |
| event_can_desequip | (slot_instance, item_template) | Valida si un objeto se puede desequipar. Debe devolver true o false. |
| event_on_equip | (slot_instance, item_template) | Se ejecuta después de que un objeto ha sido equipado exitosamente en este slot. |
| event_on_desequip | (slot_instance, item_template) | Se ejecuta después de que un objeto ha sido desequipado exitosamente de este slot. |
| event_on_attack | (slot_instance, target_entity) | Se ejecuta cuando la entidad ataca. |
| event_on_defend | (slot_instance, attacker) | Se ejecuta cuando la entidad es atacada. |
| event_on_update | (slot_instance) | Se ejecuta en cada llamada a `.RecalculateStats()`. |
| event_on_turn_start | (slot_instance) | Se ejecuta al inicio del turno de la entidad. |
| event_on_turn_end | (slot_instance) | Se ejecuta al final del turno de la entidad. |
| event_on_turn_update | (slot_instance) | Se ejecuta en cada actualización de turno del `WateManager`. |

## **Eventos de `MallState` (Estados)**

Estos eventos se definen en la plantilla de un estado y se ejecutan en la **instancia del estado** (`EntityStateInstance`) dentro de una entidad. El contexto (self) dentro de la función es la `PartyEntity` dueña.

| Evento | Parámetros | Descripción |
| :---- | :---- | :---- |
| event_on_start | (state_instance) | Se ejecuta cuando la instancia del estado se activa (pasa de false a true). |
| event_on_end | (state_instance) | Se ejecuta cuando la instancia del estado se desactiva (pasa de true a false). |
| event_on_update | (state_instance) | Se ejecuta en cada llamada a `.RecalculateStats()`. |
| event_on_turn_start | (state_instance) | Se ejecuta al inicio del turno de la entidad. |
| event_on_turn_end | (state_instance) | Se ejecuta al final del turno de la entidad. |
| event_on_turn_update | (state_instance) | Se ejecuta en cada actualización de turno del `WateManager`. |
| event_on_add_effect | (state_instance, effect_instance) | Se ejecuta después de que un efecto es añadido a este estado. |
| event_on_remove_effect | (state_instance, effect_instance) | Se ejecuta después de que un efecto es eliminado de este estado. |
| event_can_add_effect | (state_instance, effect_template) | Valida si un efecto puede ser añadido a este estado. Debe devolver true o false. |
| event_can_remove_effect | (state_instance, effect_instance) | Valida si un efecto puede ser eliminado de este estado. Debe devolver true o false. |

## **Eventos de `PocketItem` (Objetos)**

Estos eventos se definen en la plantilla de un objeto y se ejecutan en el **contexto de la plantilla del objeto**.

| Evento | Parámetros | Descripción |
| :---- | :---- | :---- |
| event_on_update | (item_template, entity) | Se ejecuta en cada llamada a `.RecalculateStats()` de la entidad que lo tiene equipado. |
| event_can_equip | (item_template, entity, slot_instance) | Valida si este objeto puede ser equipado. Debe devolver true o false. |
| event_can_desequip | (item_template, entity, slot_instance) | Valida si este objeto puede ser desequipado. Debe devolver true o false. |
| event_on_equip | (item_template, entity, slot_instance) | Se ejecuta después de que el objeto ha sido equipado. |
| event_on_desequip | (item_template, entity, slot_instance) | Se ejecuta después de que el objeto ha sido desequipado. |
| event_on_buy | (item_template, shop_instance) | Se ejecuta cuando el objeto es comprado en una tienda. |
| event_on_sell | (item_template, shop_instance) | Se ejecuta cuando el objeto es vendido en una tienda. |
| event_on_attack | (item_template, caster, target) | Se ejecuta cuando la entidad que tiene equipado este objeto ataca. |
| event_on_defense | (item_template, defender, attacker) | Se ejecuta cuando la entidad que tiene equipado este objeto es atacada. |
| event_on_turn_start | (item_template, entity) | Se ejecuta al inicio del turno de la entidad que lo tiene equipado. |
| event_on_turn_end | (item_template, entity) | Se ejecuta al final del turno de la entidad que lo tiene equipado. |
| event_on_turn_update | (item_template, entity) | Se ejecuta en cada actualización de turno del `WateManager`. |

## **Eventos de `PocketBag` (Mochilas)**

Estos eventos se definen en la plantilla de una mochila y se ejecutan en la **instancia de la mochila**.

| Evento | Parámetros | Descripción |
| :---- | :---- | :---- |
| event_on_add_item | (bag_instance, item_key, count_added) | Se ejecuta después de que uno o más objetos han sido añadidos exitosamente. |
| event_on_remove_item | (bag_instance, item_key, count_removed) | Se ejecuta después de que uno o más objetos han sido eliminados. |

