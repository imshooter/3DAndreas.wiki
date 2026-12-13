[English](A3D_GetPlayersInCone) | **Español** | [Português](A3D_GetPlayersInCone-pt-BR) | [Русский](A3D_GetPlayersInCone-ru)

Encuentra los jugadores dentro de un cono, como la vista de un guardia o la dispersión de una escopeta, primero los más cercanos.

Un jugador se mide a la altura del pecho. Con `sight`, un jugador detrás del mapa o de un objeto estático queda fuera.

```pawn
native A3D_GetPlayersInCone(
    Float:x,
    Float:y,
    Float:z,
    Float:directionX,
    Float:directionY,
    Float:directionZ,
    Float:angle,
    Float:range,
    players[],
    size = sizeof (players),
    worldid = -1,
    interiorid = -1,
    bool:sight = false,
    exceptid = INVALID_PLAYER_ID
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
| `players[]` | Los jugadores encontrados. |  |
| `size` | Espacio en `players`. | `sizeof (players)` |
| `worldid` | Mundo virtual de los jugadores, o `-1` para cualquiera. | `-1` |
| `interiorid` | Interior de los jugadores, o `-1` para cualquiera. | `-1` |
| `bool:sight` | Si el vértice tiene que ver al jugador. | `false` |
| `exceptid` | Un jugador que se deja fuera, como el que mira. | `INVALID_PLAYER_ID` |

## Devuelve

- La cantidad de jugadores escritos.

## Observaciones

El cono se abre desde su vértice a lo largo de la dirección, que no necesita una longitud concreta. `angle` es el ángulo entre esa dirección y el lado del cono, así que `10.0` da un cono de 20 grados de ancho. Un jugador está dentro cuando su pecho queda dentro del cono y a menos de `range` del vértice.

Los jugadores se escriben de más cercano a más lejano. `exceptid` deja fuera a un jugador, normalmente el que está en el vértice.

## Ejemplo

Encuentra a quién alcanza un disparo de escopeta, a lo largo de la cámara del tirador.

```pawn
stock GetShotgunTargets(playerid, targets[], size = sizeof (targets)) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:frontX,
        Float:frontY,
        Float:frontZ
    ;

    GetPlayerCameraPos(playerid, x, y, z);
    GetPlayerCameraFrontVector(playerid, frontX, frontY, frontZ);

    return A3D_GetPlayersInCone(
        x,
        y,
        z,

        frontX,
        frontY,
        frontZ,

        8.0,
        20.0,
        targets,
        size,
        GetPlayerVirtualWorld(playerid),
        GetPlayerInterior(playerid),
        true,
        playerid
    );
}
```

## Relacionado

- [A3D_GetPlayersInSphere](A3D_GetPlayersInSphere-es): Encuentra los jugadores a cierta distancia de un punto, primero los más cercanos.
- [A3D_GetActorsInCone](A3D_GetActorsInCone-es): Encuentra los actores dentro de un cono, como la vista de un guardia, primero los más cercanos.
- [A3D_IsLineOfSight](A3D_IsLineOfSight-es): Si no hay nada entre dos puntos.
