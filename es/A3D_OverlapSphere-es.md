[English](A3D_OverlapSphere) | **Español** | [Português](A3D_OverlapSphere-pt-BR) | [Русский](A3D_OverlapSphere-ru)

Encuentra todo lo que solapa una esfera.

```pawn
native A3D_OverlapSphere(
    Float:x,
    Float:y,
    Float:z,
    Float:radius,
    A3D_HIT:types[],
    hitids[],
    size = sizeof (hitids),
    worldid = -1,
    A3D_COLLIDE:flags = A3D_COLLIDE_ALL,
    interiorid = -1
);
```

## Parámetros

| Parámetro | Descripción | Por defecto |
| --- | --- | --- |
| `Float:x` | Centro en el eje X. |  |
| `Float:y` | Centro en el eje Y. |  |
| `Float:z` | Centro en el eje Z. |  |
| `Float:radius` | Radio de la esfera. |  |
| `A3D_HIT:types[]` | Qué es cada cosa encontrada. |  |
| `hitids[]` | Cuál es cada cosa encontrada, como el `hitid` de `A3D_RayCast`. |  |
| `size` | Espacio en cada array. | `sizeof (hitids)` |
| `worldid` | Mundo virtual en el que buscar, o `-1` para todos los mundos. | `-1` |
| `A3D_COLLIDE:flags` | Lo que se puede encontrar. | `A3D_COLLIDE_ALL` |
| `interiorid` | Interior al que se aplica, o `-1` para todos los interiores. | `-1` |

## Devuelve

- La cantidad de cosas escritas.

## Observaciones

Cada cuerpo encontrado se escribe una vez, sin un orden concreto. Un objeto del mapa se escribe como su modelo, así que dos objetos del mapa del mismo modelo escriben ese modelo los dos. Los jugadores solo se encuentran a pie, y las zonas nunca. Consulta [Tipos de impacto](Hit-Types-es).

Para encontrar jugadores, vehículos o actores cerca de un punto, [A3D_GetPlayersInSphere](A3D_GetPlayersInSphere-es) y sus similares miden desde su posición y los ordenan por distancia.

## Ejemplo

Cuenta los objetos con física a menos de dos metros de un jugador.

```pawn
stock CountObjectsAround(playerid) {
    new
        Float:x,
        Float:y,
        Float:z,
        A3D_HIT:types[32],
        hitids[32]
    ;

    GetPlayerPos(playerid, x, y, z);

    return A3D_OverlapSphere(
        x,
        y,
        z,

        2.0,
        types,
        hitids,

        .worldid = GetPlayerVirtualWorld(playerid),
        .flags = A3D_COLLIDE_OBJECTS
    );
}
```

## Relacionado

- [A3D_OverlapBox](A3D_OverlapBox-es): Encuentra todo lo que solapa una caja, como el espacio que necesita un vehículo o un objeto.
- [A3D_OverlapModel](A3D_OverlapModel-es): Encuentra todo lo que solaparía un modelo en una posición, como antes de colocar un objeto.
- [A3D_GetPlayersInSphere](A3D_GetPlayersInSphere-es): Encuentra los jugadores a cierta distancia de un punto, primero los más cercanos.
- [A3D_CreateExplosion](A3D_CreateExplosion-es): Aleja de un punto los objetos con física móviles que lo rodean.
