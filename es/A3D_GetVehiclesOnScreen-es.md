[English](A3D_GetVehiclesOnScreen) | **Español** | [Português](A3D_GetVehiclesOnScreen-pt-BR) | [Русский](A3D_GetVehiclesOnScreen-ru)

Encuentra los vehículos en la pantalla de un jugador, primero los más cercanos, en el mismo mundo virtual e interior, sin contar aquel en el que va.

```pawn
native A3D_GetVehiclesOnScreen(
    playerid,
    vehicles[],
    size = sizeof (vehicles),
    bool:sight = false,
    Float:range = 300.0
);
```

## Parámetros

| Parámetro | Descripción | Por defecto |
| --- | --- | --- |
| `playerid` | Jugador dueño de la pantalla. |  |
| `vehicles[]` | Los vehículos encontrados. |  |
| `size` | Espacio en `vehicles`. | `sizeof (vehicles)` |
| `bool:sight` | Si la cámara tiene que verlos, con el mapa y los objetos estáticos en medio. | `false` |
| `Float:range` | Hasta qué distancia de la cámara buscar. | `300.0` |

## Devuelve

- La cantidad de vehículos escritos.

## Observaciones

Un vehículo aparece cuando su centro está en la pantalla, a menos de `range` de la cámara, en el mismo mundo virtual e interior. El vehículo en el que va el que mira queda fuera. Con `sight`, también quedan fuera los vehículos tapados por el mapa o por un objeto estático.

## Ejemplo

```pawn
stock CountVehiclesInView(playerid) {
    new
        vehicles[64]
    ;

    return A3D_GetVehiclesOnScreen(playerid, vehicles, .sight = true, .range = 100.0);
}
```

## Relacionado

- [A3D_GetPlayersOnScreen](A3D_GetPlayersOnScreen-es): Encuentra los jugadores en la pantalla de un jugador, primero los más cercanos, en el mismo mundo virtual e interior.
- [A3D_GetActorsOnScreen](A3D_GetActorsOnScreen-es): Encuentra los actores en la pantalla de un jugador, primero los más cercanos, en el mismo mundo virtual.
- [A3D_GetVehiclesInSphere](A3D_GetVehiclesInSphere-es): Encuentra los vehículos a cierta distancia de un punto, primero los más cercanos.
