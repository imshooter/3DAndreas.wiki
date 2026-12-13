[English](A3D_GetVehiclesInSphere) | **Español** | [Português](A3D_GetVehiclesInSphere-pt-BR) | [Русский](A3D_GetVehiclesInSphere-ru)

Encuentra los vehículos a cierta distancia de un punto, primero los más cercanos.

```pawn
native A3D_GetVehiclesInSphere(
    Float:x,
    Float:y,
    Float:z,
    Float:radius,
    vehicles[],
    size = sizeof (vehicles),
    worldid = -1,
    interiorid = -1,
    bool:sight = false
);
```

## Parámetros

| Parámetro | Descripción | Por defecto |
| --- | --- | --- |
| `Float:x` | Centro en el eje X. |  |
| `Float:y` | Centro en el eje Y. |  |
| `Float:z` | Centro en el eje Z. |  |
| `Float:radius` | Distancia desde el centro. |  |
| `vehicles[]` | Los vehículos encontrados. |  |
| `size` | Espacio en `vehicles`. | `sizeof (vehicles)` |
| `worldid` | Mundo virtual de los vehículos, o `-1` para cualquiera. | `-1` |
| `interiorid` | Interior de los vehículos, o `-1` para cualquiera. | `-1` |
| `bool:sight` | Si el centro tiene que verlos, con el mapa y los objetos estáticos en medio. | `false` |

## Devuelve

- La cantidad de vehículos escritos.

## Observaciones

Un vehículo se mide desde su posición, el centro de su modelo. Con `sight`, la línea del centro a esa posición tiene que estar libre del mapa y de los objetos estáticos. Los vehículos se escriben de más cercano a más lejano.

## Ejemplo

Un mecánico repara todos los vehículos a menos de diez metros.

```pawn
stock RepairAround(playerid) {
    new
        Float:x,
        Float:y,
        Float:z,
        vehicles[32],
        count
    ;

    GetPlayerPos(playerid, x, y, z);
    count = A3D_GetVehiclesInSphere(
        x,
        y,
        z,

        10.0,
        vehicles,

        .worldid = GetPlayerVirtualWorld(playerid)
    );

    for (new i; i != count; ++i) {
        RepairVehicle(vehicles[i]);
    }
}
```

## Relacionado

- [A3D_GetPlayersInSphere](A3D_GetPlayersInSphere-es): Encuentra los jugadores a cierta distancia de un punto, primero los más cercanos.
- [A3D_GetVehicleOffsetPosition](A3D_GetVehicleOffsetPosition-es): Encuentra dónde queda en el mundo un punto dado respecto a un vehículo, tal como está colocado e inclinado ahora.
- [A3D_OverlapBox](A3D_OverlapBox-es): Encuentra todo lo que solapa una caja, como el espacio que necesita un vehículo o un objeto.
