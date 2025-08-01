# Módulo Core: Broadcast y Mensajes

Este módulo proporciona las herramientas de comunicación interna de Systemall. Permite que los diferentes subsistemas (Combate, Inventario, Entidades, etc.) se notifiquen entre sí sobre eventos importantes sin necesidad de estar directamente acoplados.

## Sistema de Broadcast

El sistema de broadcast es un gestor de eventos global que sigue el patrón de diseño Observador. Permite que cualquier parte del código se "suscriba" a un evento y reaccione cuando otra parte del código lo "publica".

1. **Suscripción**: Un sistema (ej: la UI) le dice al broadcast que quiere ser notificado cuando ocurra un evento específico (ej: "BATTLE_VICTORY").
2. **Publicación**: Otro sistema (ej: el `WateManager`) detecta que la batalla ha terminado y publica el evento "BATTLE_VICTORY", adjuntando datos relevantes como las recompensas.
3. **Notificación**: El sistema de broadcast avisa a todos los sistemas que se suscribieron, ejecutando sus funciones de callback con los datos del evento.

### API

#### `mall_broadcast_subscribe(event_key, callback)`
> Suscribe una función callback para que se ejecute cuando se publique el evento event_key.

| Argumento     |  Tipo         | Descripción                        |
| ------------- | ------------- | ---------------------------------- |
| event_key     | String        | La llave del evento a escuchar (ej: "ON_ENTITY_DEFEATED"). |
| callback      | Function      | La función a ejecutar. Recibirá un struct con los datos del evento. `function(data) {}`|
***
#### `mall_broadcast_post(event_key, [data])`
> Publica un evento, ejecutando todas las funciones suscritas y pasándoles el struct de data opcional.

| Argumento     |  Tipo         | Descripción                        |
| ------------- | ------------- | ---------------------------------- |
| event_key     | String        | La llave del evento a publicar (ej: "ON_ENTITY_DEFEATED"). |
| [data]        | Struct        | struct opcional con datos relevantes para el evento. |
***
#### `mall_broadcast_unsubscribe(event_key, callback)`
> Elimina una suscripción previamente creada.

| Argumento     |  Tipo         | Descripción                        |
| ------------- | ------------- | ---------------------------------- |
| event_key     | String        | La llave del evento a desuscribirse (ej: "ON_ENTITY_DEFEATED"). |
| [data]        | Struct        | La misma referencia de función que se usó para suscribirse.|

## Sistema de Mensajes

El sistema de mensajes es una cola simple (FIFO: First-In, First-Out) diseñada para gestionar los mensajes de texto que se muestran al jugador en la interfaz (ej: "¡Jon ha sido envenenado!", "Se encontró una Poción").

1. **Añadir**: Cualquier sistema puede añadir un mensaje a la cola global usando mall_message_add().
2. **Obtener**: Un objeto de la UI, en su evento `Step` o `Draw`, comprueba si hay mensajes en la cola con `mall_message_is_empty()` y los obtiene uno por uno con `mall_message_get_next()` para mostrarlos en pantalla.

### API

#### `mall_message_add(text, [color], [icon])`
> Añade un nuevo mensaje a la cola.

| Argumento  |  Tipo          | Descripción                                           |
| ---------- | -------------  | ----------------------------------------------------- |
| text       | String         | El texto del mensaje.                                 |
| [color]    | Constant.Color | El color del texto. Default: c_white                  |
| [icon]     | Asset.Sprite   | Un ícono opcional para el mensaje. Default: undefined |
***
#### `mall_message_get_next()`
> Devuelve y elimina el siguiente mensaje de la cola

***
#### `mall_message_is_empty()`
> Devuelve `true` si no hay mensajes en la cola.

***
#### `mall_message_clear`
> Elimina todos los mensajes de la cola.

## Ejemplos

```gml
// --- En un evento de un comando ---
function EVT_CMD_Execute_Poison(caster, target, params) {
    target.EffectAdd("EFFECT_POISON_TICK");
    
    // Añadir un mensaje a la cola para notificar al jugador
    var target_name = target.vars.display_name_key;
    mall_message_add(target_name + " ha sido envenenado.", c_lime);
}


// --- En un objeto de la UI (ej: Step Event) ---
if (!mall_message_is_empty() && !is_displaying_message) {
    var next_message = mall_message_get_next();
    display_message_on_screen(next_message.text, next_message.color);
}
```
