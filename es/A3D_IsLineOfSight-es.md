[English](A3D_IsLineOfSight) | **Español** | [Português](A3D_IsLineOfSight-pt-BR) | [Русский](A3D_IsLineOfSight-ru)

Si no hay nada entre dos puntos.

Se detiene en lo primero que encuentra, así que es más barata que `A3D_RayCast`.

```pawn
native bool:A3D_IsLineOfSight(
    Float:x1,
    Float:y1,
    Float:z1,
    Float:x2,
    Float:y2,
    Float:z2,
    worldid = -1,
    A3D_COLLIDE:flags = A3D_COLLIDE_MAP | A3D_COLLIDE_STATIC,
    interiorid = -1
);
```

## Parámetros

| Parámetro | Descripción | Por defecto |
| --- | --- | --- |
| `Float:x1` | Primer punto en el eje X. |  |
| `Float:y1` | Primer punto en el eje Y. |  |
| `Float:z1` | Primer punto en el eje Z. |  |
| `Float:x2` | Segundo punto en el eje X. |  |
| `Float:y2` | Segundo punto en el eje Y. |  |
| `Float:z2` | Segundo punto en el eje Z. |  |
| `worldid` | Mundo virtual en el que buscar, o `-1` para todos los mundos. | `-1` |
| `A3D_COLLIDE:flags` | Lo que tapa la vista: el mapa y los objetos estáticos por defecto. | `A3D_COLLIDE_MAP | A3D_COLLIDE_STATIC` |
| `interiorid` | Interior al que se aplica, o `-1` para todos los interiores. | `-1` |

## Devuelve

- `true` si los puntos se ven entre sí.
- `false` si hay algo entre ellos.

## Observaciones

Por defecto, solo el mapa y los objetos estáticos tapan la vista, porque un jugador o un vehículo en medio rara vez esconde a alguien por mucho tiempo. Otros flags los añaden. Con `A3D_COLLIDE_WATER`, la superficie del agua también tapa, así que un buceador no ve la orilla.

La consulta se detiene en lo primero que encuentra y no calcula el punto, lo que la hace más barata que [A3D_RayCast](A3D_RayCast-es).

## Ejemplo

Dice si un actor guardia ve a un jugador, de ojos a ojos.

```pawn
stock bool:DoesGuardSee(actorid, playerid) {
    new
        Float:guardX,
        Float:guardY,
        Float:guardZ,
        Float:x,
        Float:y,
        Float:z
    ;

    GetActorPos(actorid, guardX, guardY, guardZ);
    GetPlayerPos(playerid, x, y, z);

    return A3D_IsLineOfSight(
        guardX,
        guardY,
        guardZ + 0.7,

        x,
        y,
        z + 0.7,

        GetPlayerVirtualWorld(playerid)
    );
}
```

## Relacionado

- [A3D_RayCast](A3D_RayCast-es): Encuentra lo primero que toca un segmento entre dos puntos.
- [A3D_GetPlayersInCone](A3D_GetPlayersInCone-es): Encuentra los jugadores dentro de un cono, como la vista de un guardia o la dispersión de una escopeta, primero los más cercanos.
- [A3D_IsPointOnScreen](A3D_IsPointOnScreen-es): Si un punto aparece en la pantalla de un jugador.
