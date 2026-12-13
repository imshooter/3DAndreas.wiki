[English](A3D_MeasureRoute) | **Español** | [Português](A3D_MeasureRoute-pt-BR) | [Русский](A3D_MeasureRoute-ru)

Mide la mejor ruta entre dos puntos sin guardarla, lo que es más rápido que encontrarla.

```pawn
native bool:A3D_MeasureRoute(
    Float:fromX,
    Float:fromY,
    Float:fromZ,
    Float:toX,
    Float:toY,
    Float:toZ,
    &Float:length,
    &Float:time,
    A3D_ROUTE:type = A3D_ROUTE_FASTEST,
    Float:heading = -1.0,
    Float:reach = 300.0
);
```

## Parámetros

| Parámetro | Descripción | Por defecto |
| --- | --- | --- |
| `Float:fromX` | Inicio en el eje X. |  |
| `Float:fromY` | Inicio en el eje Y. |  |
| `Float:fromZ` | Inicio en el eje Z. |  |
| `Float:toX` | Final en el eje X. |  |
| `Float:toY` | Final en el eje Y. |  |
| `Float:toZ` | Final en el eje Z. |  |
| `&Float:length` | Longitud de la ruta, en metros. |  |
| `&Float:time` | Tiempo que lleva la ruta, en segundos. |  |
| `A3D_ROUTE:type` | Cómo pondera la ruta los caminos. | `A3D_ROUTE_FASTEST` |
| `Float:heading` | Dirección a la que mira el vehículo al inicio, o `-1.0` para ninguna. | `-1.0` |
| `Float:reach` | A qué distancia de cada extremo buscar un camino, en metros. | `300.0` |

## Devuelve

- `true` si se encontró una ruta.
- `false` si no hay ningún camino al alcance o si los extremos no están conectados.

## Observaciones

Encuentra la ruta como [A3D_FindRoute](A3D_FindRoute-es), pero no guarda los puntos, lo que la hace unas tres veces más rápida. Sirve para precios, clasificaciones y comprobaciones que solo necesitan un número.

## Ejemplo

Da el precio y el tiempo de un viaje en taxi antes de empezar.

```pawn
stock QuoteFare(playerid, Float:x, Float:y, Float:z) {
    new
        Float:fromX,
        Float:fromY,
        Float:fromZ,
        Float:length,
        Float:time
    ;

    GetPlayerPos(playerid, fromX, fromY, fromZ);

    if (!A3D_MeasureRoute(fromX, fromY, fromZ, x, y, z, length, time)) {
        SendClientMessage(playerid, -1, "No road leads there.");

        return;
    }

    SendClientMessage(
        playerid,
        -1,
        "The ride costs $%i and takes about %i minutes.",
        50 + floatround(length / 20.0),
        floatround(time / 60.0, floatround_ceil)
    );
}
```

## Relacionado

- [A3D_FindRoute](A3D_FindRoute-es): Encuentra la mejor ruta entre dos puntos por los caminos del juego.
- [A3D_FindNearestByRoute](A3D_FindNearestByRoute-es): Encuentra a cuál de varios puntos llega primero la mejor ruta desde un punto, como el hospital más cercano por carretera y no en línea recta.
- [A3D_GetRouteLength](A3D_GetRouteLength-es): Longitud de una ruta, en metros.
