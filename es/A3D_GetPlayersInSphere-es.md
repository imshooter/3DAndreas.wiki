[English](A3D_GetPlayersInSphere) | **Español** | [Português](A3D_GetPlayersInSphere-pt-BR) | [Русский](A3D_GetPlayersInSphere-ru)

Encuentra los jugadores a cierta distancia de un punto, primero los más cercanos.

Quedan fuera los jugadores que no aparecieron, que están muertos o que están en modo espectador.

```pawn
native A3D_GetPlayersInSphere(
    Float:x,
    Float:y,
    Float:z,
    Float:radius,
    players[],
    size = sizeof (players),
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
| `players[]` | Los jugadores encontrados. |  |
| `size` | Espacio en `players`. | `sizeof (players)` |
| `worldid` | Mundo virtual de los jugadores, o `-1` para cualquiera. | `-1` |
| `interiorid` | Interior de los jugadores, o `-1` para cualquiera. | `-1` |
| `bool:sight` | Si el centro tiene que verlos, con el mapa y los objetos estáticos en medio. | `false` |

## Devuelve

- La cantidad de jugadores escritos.

## Observaciones

Un jugador se mide desde su posición, el centro del cuerpo, cerca de un metro por encima de los pies. Quedan fuera los jugadores que no aparecieron, que están muertos o que están en modo espectador. Los jugadores en vehículos también se encuentran, en su propia posición.

Con `sight`, la línea del centro al pecho de cada jugador tiene que estar libre del mapa y de los objetos estáticos, en el mundo virtual pedido.

Los jugadores se escriben de más cercano a más lejano, tantos como permita `size`.

## Ejemplo

Hiere a los jugadores que alcanza una explosión, pero no a los que están detrás de una pared.

```pawn
stock HurtAround(Float:x, Float:y, Float:z, Float:radius, worldid) {
    new
        players[MAX_PLAYERS],
        count = A3D_GetPlayersInSphere(x, y, z, radius, players, .worldid = worldid, .sight = true),
        Float:health
    ;

    for (new i; i != count; ++i) {
        GetPlayerHealth(players[i], health);
        SetPlayerHealth(players[i], health - 30.0);
    }
}
```

## Relacionado

- [A3D_GetPlayersInCone](A3D_GetPlayersInCone-es): Encuentra los jugadores dentro de un cono, como la vista de un guardia o la dispersión de una escopeta, primero los más cercanos.
- [A3D_GetVehiclesInSphere](A3D_GetVehiclesInSphere-es): Encuentra los vehículos a cierta distancia de un punto, primero los más cercanos.
- [A3D_GetActorsInSphere](A3D_GetActorsInSphere-es): Encuentra los actores a cierta distancia de un punto, primero los más cercanos.
- [A3D_OverlapSphere](A3D_OverlapSphere-es): Encuentra todo lo que solapa una esfera.
