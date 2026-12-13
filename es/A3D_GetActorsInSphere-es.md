[English](A3D_GetActorsInSphere) | **Español** | [Português](A3D_GetActorsInSphere-pt-BR) | [Русский](A3D_GetActorsInSphere-ru)

Encuentra los actores a cierta distancia de un punto, primero los más cercanos.

```pawn
native A3D_GetActorsInSphere(
    Float:x,
    Float:y,
    Float:z,
    Float:radius,
    actors[],
    size = sizeof (actors),
    worldid = -1,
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
| `actors[]` | Los actores encontrados. |  |
| `size` | Espacio en `actors`. | `sizeof (actors)` |
| `worldid` | Mundo virtual de los actores, o `-1` para cualquiera. | `-1` |
| `bool:sight` | Si el centro tiene que verlos, con el mapa y los objetos estáticos en medio. | `false` |

## Devuelve

- La cantidad de actores escritos.

## Observaciones

Los actores no tienen interior, así que solo los filtra el mundo virtual. Con `sight`, la línea del centro al pecho de cada actor tiene que estar libre del mapa y de los objetos estáticos. Los actores se escriben de más cercano a más lejano.

## Ejemplo

Los actores cerca de un disparo levantan las manos.

```pawn
public OnPlayerWeaponShot(playerid, WEAPON:weaponid, BULLET_HIT_TYPE:hittype, hitid, Float:fX, Float:fY, Float:fZ) {
    new
        Float:x,
        Float:y,
        Float:z,
        actors[16],
        count
    ;

    GetPlayerPos(playerid, x, y, z);
    count = A3D_GetActorsInSphere(
        x,
        y,
        z,

        15.0,
        actors,

        .worldid = GetPlayerVirtualWorld(playerid)
    );

    for (new i; i != count; ++i) {
        ApplyActorAnimation(actors[i], "SHOP", "SHP_Rob_HandsUp", 4.1, false, true, true, true, 0);
    }

    return 1;
}
```

## Relacionado

- [A3D_GetActorsInCone](A3D_GetActorsInCone-es): Encuentra los actores dentro de un cono, como la vista de un guardia, primero los más cercanos.
- [A3D_GetPlayersInSphere](A3D_GetPlayersInSphere-es): Encuentra los jugadores a cierta distancia de un punto, primero los más cercanos.
