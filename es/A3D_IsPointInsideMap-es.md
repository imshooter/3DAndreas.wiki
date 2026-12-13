[English](A3D_IsPointInsideMap) | **Español** | [Português](A3D_IsPointInsideMap-pt-BR) | [Русский](A3D_IsPointInsideMap-ru)

Si un punto está dentro de la colisión del mapa, como un jugador que cayó bajo el suelo o dentro de un modelo cerrado.

La superficie de encima del punto tiene que verse por detrás, y ningún suelo debajo de él tiene que verse por arriba. Así, un punto bajo un puente, un techo o el suelo de un interior colocado en el cielo está al aire libre. Un punto dentro de una caja o una esfera del mapa está dentro.

```pawn
native bool:A3D_IsPointInsideMap(
    Float:x,
    Float:y,
    Float:z,
    &Float:depth = 0.0,
    worldid = -1,
    interiorid = -1
);
```

## Parámetros

| Parámetro | Descripción | Por defecto |
| --- | --- | --- |
| `Float:x` | Punto en el eje X. |  |
| `Float:y` | Punto en el eje Y. |  |
| `Float:z` | Punto en el eje Z. |  |
| `&Float:depth` | Cuánto por debajo de la superficie de encima está el punto; `0.0` dentro de una caja o una esfera. | `0.0` |
| `worldid` | Mundo virtual, por los objetos del mapa quitados en él, o `-1` para todos los mundos. | `-1` |
| `interiorid` | Interior al que se aplica, o `-1` para todos los interiores. | `-1` |

## Devuelve

- `true` si el punto está dentro del mapa.
- `false` si está al aire libre.

## Cómo funciona

La colisión del juego es una piel de caras sin nada dentro, y cada cara es sólida solo por un lado. La native mira hacia arriba y hacia abajo desde el punto:

1. Un punto dentro de una caja o una esfera del mapa está dentro, con un `depth` de `0.0`.
2. Si no, sale un rayo hacia arriba. La primera cara que encuentra tiene que verse por detrás, es decir, desde dentro del modelo. Una cara vista de frente, o ninguna cara, deja el punto al aire libre.
3. Después sale un rayo hacia abajo. Si la primera cara de abajo se ve de frente, es un suelo bajo el punto y el punto está al aire libre. Esto es lo que deja fuera del mapa un punto bajo un puente, bajo un techo o bajo un interior colocado en el cielo.

`depth` es la distancia del punto hasta la cara de encima. Los objetos del mapa quitados en `worldid` con [A3D_RemoveBuilding](A3D_RemoveBuilding-es) no cuentan. Solo cuenta el mapa, no los objetos con física ni los estáticos.

## Límites

Un punto dentro de un modelo sin cara de abajo, como una roca puesta sobre el terreno, ve el terreno de abajo por arriba y cuenta como al aire libre. Un punto bajo el terreno o dentro de un modelo cerrado sí se detecta. Por todo Los Santos, cada punto a un metro sobre el suelo quedó al aire libre, y 354 de 400 puntos a tres metros bajo el suelo quedaron dentro.

## Ejemplo

Devuelve al mapa, cada pocos segundos, a los jugadores que cayeron por debajo de él.

```pawn
forward @Rescue_Check();
public @Rescue_Check() {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:depth,
        Float:groundZ
    ;

    for (new playerid; playerid != MAX_PLAYERS; ++playerid) {
        if (GetPlayerState(playerid) != PLAYER_STATE_ONFOOT) {
            continue;
        }

        GetPlayerPos(playerid, x, y, z);

        if (!A3D_IsPointInsideMap(x, y, z, depth, GetPlayerVirtualWorld(playerid))) {
            continue;
        }

        if (A3D_FindGround(x, y, z + depth + 2.0, groundZ, GetPlayerVirtualWorld(playerid))) {
            SetPlayerPos(playerid, x, y, groundZ + 1.0);
        }
    }

    return 1;
}

public OnGameModeInit() {
    SetTimer("@Rescue_Check", 3000, true);

    return 1;
}
```

## Relacionado

- [A3D_FindGround](A3D_FindGround-es): Encuentra el suelo bajo un punto.
- [A3D_FindRandomPoint](A3D_FindRandomPoint-es): Encuentra un lugar aleatorio en el suelo alrededor de un punto donde quepa algo, como un spawn o un ítem tirado.
- [A3D_RemoveBuilding](A3D_RemoveBuilding-es): Quita los objetos del mapa de un modelo alrededor de un punto, como `RemoveBuildingForPlayer` hace con lo que ven los jugadores.
