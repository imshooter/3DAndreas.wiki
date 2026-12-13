[English](A3D_GetNearestPathPoint) | **Español** | [Português](A3D_GetNearestPathPoint-pt-BR) | [Русский](A3D_GetNearestPathPoint-ru)

Encuentra el punto más cercano de un camino que puede usar una ruta, y la dirección del camino en ese punto.

En una calle de sentido único, el ángulo apunta en el sentido del tráfico, lo que coloca un vehículo en la carretera mirando hacia el lado correcto.

```pawn
native bool:A3D_GetNearestPathPoint(
    Float:x,
    Float:y,
    Float:z,
    &Float:pathX,
    &Float:pathY,
    &Float:pathZ,
    &Float:angle = 0.0,
    A3D_ROUTE:type = A3D_ROUTE_FASTEST,
    Float:reach = 100.0
);
```

## Parámetros

| Parámetro | Descripción | Por defecto |
| --- | --- | --- |
| `Float:x` | Punto en el eje X. |  |
| `Float:y` | Punto en el eje Y. |  |
| `Float:z` | Punto en el eje Z. |  |
| `&Float:pathX` | Punto del camino en el eje X. |  |
| `&Float:pathY` | Punto del camino en el eje Y. |  |
| `&Float:pathZ` | Punto del camino en el eje Z. |  |
| `&Float:angle` | Dirección del camino, como la recibe `SetVehicleZAngle`. | `0.0` |
| `A3D_ROUTE:type` | Qué caminos cuentan. | `A3D_ROUTE_FASTEST` |
| `Float:reach` | Hasta qué distancia buscar, en metros. | `100.0` |

## Devuelve

- `true` si hay un camino al alcance.
- `false` si no lo hay.

## Observaciones

El punto está sobre la línea del camino, que va por el centro de la carretera. En una calle de sentido único, `angle` apunta en el sentido del tráfico, y en una de doble sentido apunta en uno de los dos sentidos. `A3D_ROUTE_TRAFFIC` solo encuentra las carreteras por las que va el tráfico del juego, lo que mantiene un vehículo creado fuera de callejones y estacionamientos.

## Ejemplo

Coloca un vehículo en la carretera más cercana, en el sentido del tráfico.

```pawn
stock SpawnOnRoad(modelid, Float:x, Float:y, Float:z) {
    new
        Float:roadX,
        Float:roadY,
        Float:roadZ,
        Float:angle
    ;

    if (!A3D_GetNearestPathPoint(x, y, z, roadX, roadY, roadZ, angle, A3D_ROUTE_TRAFFIC)) {
        return INVALID_VEHICLE_ID;
    }

    return CreateVehicle(modelid, roadX, roadY, roadZ + 1.0, angle, -1, -1, 600);
}
```

## Relacionado

- [A3D_FindRoute](A3D_FindRoute-es): Encuentra la mejor ruta entre dos puntos por los caminos del juego.
- [A3D_GetNearestWalkPoint](A3D_GetNearestWalkPoint-es): Encuentra el punto más cercano de la malla de navegación, donde puede estar de pie un peatón.
