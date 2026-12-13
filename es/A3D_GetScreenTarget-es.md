[English](A3D_GetScreenTarget) | **Español** | [Português](A3D_GetScreenTarget-pt-BR) | [Русский](A3D_GetScreenTarget-ru)

Encuentra qué muestra un punto de la pantalla de un jugador, como el lugar donde hizo clic en una cuadrícula de text draws.

El jugador y el vehículo en el que va nunca se tocan.

```pawn
native bool:A3D_GetScreenTarget(
    playerid,
    Float:screenX,
    Float:screenY,
    &Float:x,
    &Float:y,
    &Float:z,
    &A3D_HIT:type = A3D_HIT_MAP,
    &hitid = 0,
    &material = 0,
    Float:range = 100.0,
    A3D_COLLIDE:flags = A3D_COLLIDE_ALL
);
```

## Parámetros

| Parámetro | Descripción | Por defecto |
| --- | --- | --- |
| `playerid` | Jugador dueño de la pantalla. |  |
| `Float:screenX` | Punto en horizontal sobre la pantalla. |  |
| `Float:screenY` | Punto en vertical sobre la pantalla. |  |
| `&Float:x` | Punto mostrado en el eje X. |  |
| `&Float:y` | Punto mostrado en el eje Y. |  |
| `&Float:z` | Punto mostrado en el eje Z. |  |
| `&A3D_HIT:type` | Lo que muestra. | `A3D_HIT_MAP` |
| `&hitid` | Modelo del objeto del mapa, o el objeto con física, objeto estático, jugador, vehículo o actor. | `0` |
| `&material` | Superficie del juego que muestra. | `0` |
| `Float:range` | Hasta qué distancia mirar. | `100.0` |
| `A3D_COLLIDE:flags` | Lo que se puede mostrar. | `A3D_COLLIDE_ALL` |

## Devuelve

- `true` si allí se muestra algo dentro de `range`.
- `false` si no se muestra nada o si el jugador todavía no envió una cámara.

## Observaciones

El rayo sale de la cámara y pasa por el punto de la pantalla. El jugador y el vehículo en el que va nunca se tocan. Todo lo demás funciona como en [A3D_RayCast](A3D_RayCast-es).

Un text draw en el que hace clic un jugador no da ninguna posición, solo qué text draw fue. Una cuadrícula de text draws en los que se puede hacer clic convierte cada clic en un punto de la pantalla, y esta native convierte ese punto en un lugar del mundo.

## Ejemplo

Un ataque aéreo sobre el lugar en el que hace clic un jugador, en una cuadrícula de seis celdas.

```pawn
static
    PlayerText:gCells[MAX_PLAYERS][6]
;

stock ShowStrikeGrid(playerid) {
    for (new i; i != 6; ++i) {
        gCells[playerid][i] = CreatePlayerTextDraw(
            playerid,
            106.7 + float(i % 3) * 213.3,
            112.0 + float(i / 3) * 224.0,
            "+"
        );
        PlayerTextDrawTextSize(playerid, gCells[playerid][i], 40.0, 40.0);
        PlayerTextDrawSetSelectable(playerid, gCells[playerid][i], true);
        PlayerTextDrawShow(playerid, gCells[playerid][i]);
    }

    SelectTextDraw(playerid, 0xFF0000FF);
}

public OnPlayerClickPlayerTextDraw(playerid, PlayerText:playertextid) {
    new
        Float:x,
        Float:y,
        Float:z,
        A3D_HIT:type,
        hitid,
        material
    ;

    for (new i; i != 6; ++i) {
        if (gCells[playerid][i] != playertextid) {
            continue;
        }

        if (A3D_GetScreenTarget(
            playerid,
            106.7 + float(i % 3) * 213.3,
            112.0 + float(i / 3) * 224.0,

            x,
            y,
            z,

            type,
            hitid,
            material,
            300.0
        )) {
            CreateExplosion(x, y, z, 7, 10.0);
        }

        return 1;
    }

    return 0;
}
```

## Relacionado

- [A3D_ScreenToWorld](A3D_ScreenToWorld-es): Encuentra la dirección hacia la que mira un punto de la pantalla de un jugador, desde la posición de su cámara.
- [A3D_GetPlayerTarget](A3D_GetPlayerTarget-es): Encuentra a qué mira un jugador, desde su cámara.
- [A3D_RayCast](A3D_RayCast-es): Encuentra lo primero que toca un segmento entre dos puntos.
