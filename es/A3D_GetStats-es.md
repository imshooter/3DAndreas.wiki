[English](A3D_GetStats) | **Español** | [Português](A3D_GetStats-pt-BR) | [Русский](A3D_GetStats-ru)

Lo que ha hecho el componente desde que arrancó el servidor.

```pawn
native bool:A3D_GetStats(&active, &updates, &Float:milliseconds);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `&active` | Cuerpos despiertos ahora: objetos con física móviles, zonas, y los jugadores, vehículos y actores en movimiento. |
| `&updates` | Actualizaciones de objetos enviadas a los jugadores. |
| `&Float:milliseconds` | Tiempo dedicado a simular y a enviar actualizaciones. |

## Devuelve

- `true` si se escribieron los números.

## Observaciones

`updates` cuenta los cambios de objetos enviados desde que arrancó el servidor: uno por cada movimiento, parada o colocación de un objeto, sea cual sea la cantidad de jugadores que lo reciben.

`milliseconds` es el tiempo dedicado a simular y a calcular las actualizaciones, sin los callbacks que llama el componente. Léelo dos veces y divide la diferencia por los segundos entre las dos lecturas para obtener el costo por segundo. Consulta [Rendimiento](Performance-es).

## Ejemplo

Imprime lo que gastó el componente en el último minuto.

```pawn
static
    gLastUpdates,
    Float:gLastMilliseconds
;

forward @Stats_Print();
public @Stats_Print() {
    new
        active,
        updates,
        Float:milliseconds
    ;

    A3D_GetStats(active, updates, milliseconds);
    printf(
        "3DAndreas: %i bodies awake, %i updates and %.1f ms in the last minute",
        active,
        updates - gLastUpdates,
        milliseconds - gLastMilliseconds
    );
    gLastUpdates = updates;
    gLastMilliseconds = milliseconds;

    return 1;
}

public OnGameModeInit() {
    SetTimer("@Stats_Print", 60000, true);

    return 1;
}
```

## Relacionado

- [A3D_SetSyncError](A3D_SetSyncError-es): Fija cuánto puede alejarse del cuerpo el objeto que ven los jugadores antes de enviar un nuevo movimiento.
- [A3D_IsMoving](A3D_IsMoving-es): Si un objeto con física móvil está despierto, o si un objeto estático o una zona va de camino con `A3D_MoveObject`.
