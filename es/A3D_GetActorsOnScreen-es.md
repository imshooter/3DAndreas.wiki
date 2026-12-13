[English](A3D_GetActorsOnScreen) | **Español** | [Português](A3D_GetActorsOnScreen-pt-BR) | [Русский](A3D_GetActorsOnScreen-ru)

Encuentra los actores en la pantalla de un jugador, primero los más cercanos, en el mismo mundo virtual.

```pawn
native A3D_GetActorsOnScreen(
    playerid,
    actors[],
    size = sizeof (actors),
    bool:sight = false,
    Float:range = 300.0
);
```

## Parámetros

| Parámetro | Descripción | Por defecto |
| --- | --- | --- |
| `playerid` | Jugador dueño de la pantalla. |  |
| `actors[]` | Los actores encontrados. |  |
| `size` | Espacio en `actors`. | `sizeof (actors)` |
| `bool:sight` | Si la cámara tiene que verlos, con el mapa y los objetos estáticos en medio. | `false` |
| `Float:range` | Hasta qué distancia de la cámara buscar. | `300.0` |

## Devuelve

- La cantidad de actores escritos.

## Observaciones

Un actor aparece cuando su pecho está en la pantalla, a menos de `range` de la cámara, en el mismo mundo virtual. Los actores no tienen interior. Con `sight`, también quedan fuera los actores tapados por el mapa o por un objeto estático.

## Ejemplo

Los actores a los que mira un jugador se giran hacia él.

```pawn
stock FaceViewer(playerid) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:actorX,
        Float:actorY,
        Float:actorZ,
        actors[8],
        count = A3D_GetActorsOnScreen(playerid, actors, .sight = true, .range = 20.0)
    ;

    GetPlayerPos(playerid, x, y, z);

    for (new i; i != count; ++i) {
        GetActorPos(actors[i], actorX, actorY, actorZ);
        SetActorFacingAngle(actors[i], atan2(actorX - x, y - actorY));
    }
}
```

## Relacionado

- [A3D_GetPlayersOnScreen](A3D_GetPlayersOnScreen-es): Encuentra los jugadores en la pantalla de un jugador, primero los más cercanos, en el mismo mundo virtual e interior.
- [A3D_GetActorsInCone](A3D_GetActorsInCone-es): Encuentra los actores dentro de un cono, como la vista de un guardia, primero los más cercanos.
