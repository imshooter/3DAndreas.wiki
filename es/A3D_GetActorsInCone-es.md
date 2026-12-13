[English](A3D_GetActorsInCone) | **Español** | [Português](A3D_GetActorsInCone-pt-BR) | [Русский](A3D_GetActorsInCone-ru)

Encuentra los actores dentro de un cono, como la vista de un guardia, primero los más cercanos.

Un actor se mide a la altura del pecho.

```pawn
native A3D_GetActorsInCone(
    Float:x,
    Float:y,
    Float:z,
    Float:directionX,
    Float:directionY,
    Float:directionZ,
    Float:angle,
    Float:range,
    actors[],
    size = sizeof (actors),
    worldid = -1,
    bool:sight = false
);
```

## Parámetros

| Parámetro | Descripción | Por defecto |
| --- | --- | --- |
| `Float:x` | Vértice del cono en el eje X. |  |
| `Float:y` | Vértice en el eje Y. |  |
| `Float:z` | Vértice en el eje Z. |  |
| `Float:directionX` | Dirección del cono en el eje X. |  |
| `Float:directionY` | Dirección en el eje Y. |  |
| `Float:directionZ` | Dirección en el eje Z. |  |
| `Float:angle` | Ángulo entre la dirección y el lado del cono, en grados. |  |
| `Float:range` | Longitud del cono. |  |
| `actors[]` | Los actores encontrados. |  |
| `size` | Espacio en `actors`. | `sizeof (actors)` |
| `worldid` | Mundo virtual de los actores, o `-1` para cualquiera. | `-1` |
| `bool:sight` | Si el vértice tiene que verlos, con el mapa y los objetos estáticos en medio. | `false` |

## Devuelve

- La cantidad de actores escritos.

## Observaciones

El cono funciona como en [A3D_GetPlayersInCone](A3D_GetPlayersInCone-es), medido en el pecho de cada actor.

## Ejemplo

Dice si un jugador está frente a un tendero, desde el punto de vista del jugador.

```pawn
stock bool:IsFacingShopkeeper(playerid, actorid) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:angle,
        actors[4],
        count
    ;

    GetPlayerPos(playerid, x, y, z);
    GetPlayerFacingAngle(playerid, angle);
    count = A3D_GetActorsInCone(
        x,
        y,
        z + 0.5,

        -floatsin(angle, degrees),
        floatcos(angle, degrees),
        0.0,
        30.0,
        4.0,
        actors,

        .worldid = GetPlayerVirtualWorld(playerid),
        .sight = true
    );

    for (new i; i != count; ++i) {
        if (actors[i] == actorid) {
            return true;
        }
    }

    return false;
}
```

## Relacionado

- [A3D_GetActorsInSphere](A3D_GetActorsInSphere-es): Encuentra los actores a cierta distancia de un punto, primero los más cercanos.
- [A3D_GetPlayersInCone](A3D_GetPlayersInCone-es): Encuentra los jugadores dentro de un cono, como la vista de un guardia o la dispersión de una escopeta, primero los más cercanos.
