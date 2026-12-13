[English](A3D_WorldToScreen) | **Español** | [Português](A3D_WorldToScreen-pt-BR) | [Русский](A3D_WorldToScreen-ru)

Encuentra dónde aparece un punto del mundo en la pantalla de un jugador.

Un punto al lado de la pantalla recibe coordenadas fuera de ella.

```pawn
native bool:A3D_WorldToScreen(playerid, Float:x, Float:y, Float:z, &Float:screenX, &Float:screenY);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `playerid` | Jugador dueño de la pantalla. |
| `Float:x` | Punto en el eje X. |
| `Float:y` | Punto en el eje Y. |
| `Float:z` | Punto en el eje Z. |
| `&Float:screenX` | Dónde aparece en horizontal sobre la pantalla. |
| `&Float:screenY` | Dónde aparece en vertical sobre la pantalla. |

## Devuelve

- `true` si el punto está delante de la cámara.
- `false` si está detrás o si el jugador todavía no envió una cámara.

## Observaciones

Las coordenadas son las de los text draws: 640 unidades de ancho y 448 de alto, desde la esquina superior izquierda, sea cual sea la resolución del jugador. [La pantalla](Screen-es) explica cómo se calculan a partir de la cámara que envía el cliente.

Un punto al lado o por encima de la pantalla recibe coordenadas fuera de ella, lo que permite que una flecha en el borde apunte hacia él. Un punto detrás de la cámara no recibe ninguna y la native devuelve `false`. No se comprueba nada en medio, así que el punto puede estar tapado por una pared. [A3D_IsPointOnScreen](A3D_IsPointOnScreen-es) puede comprobarlo.

## Ejemplo

Mantiene una marca sobre un vehículo en la pantalla de un jugador.

```pawn
static
    PlayerText:gMark[MAX_PLAYERS] = { INVALID_PLAYER_TEXT_DRAW, ... }
;

forward @Mark_Update(playerid, vehicleid);
public @Mark_Update(playerid, vehicleid) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:screenX,
        Float:screenY
    ;

    GetVehiclePos(vehicleid, x, y, z);

    if (!A3D_WorldToScreen(playerid, x, y, z + 1.5, screenX, screenY)) {
        PlayerTextDrawHide(playerid, gMark[playerid]);

        return 1;
    }

    PlayerTextDrawSetPos(playerid, gMark[playerid], screenX, screenY);
    PlayerTextDrawShow(playerid, gMark[playerid]);

    return 1;
}

stock MarkVehicle(playerid, vehicleid) {
    gMark[playerid] = CreatePlayerTextDraw(playerid, 0.0, 0.0, "V");
    SetTimerEx("@Mark_Update", 100, true, "ii", playerid, vehicleid);
}
```

## Relacionado

- [A3D_ScreenToWorld](A3D_ScreenToWorld-es): Encuentra la dirección hacia la que mira un punto de la pantalla de un jugador, desde la posición de su cámara.
- [A3D_IsPointOnScreen](A3D_IsPointOnScreen-es): Si un punto aparece en la pantalla de un jugador.
- [A3D_GetPlayersOnScreen](A3D_GetPlayersOnScreen-es): Encuentra los jugadores en la pantalla de un jugador, primero los más cercanos, en el mismo mundo virtual e interior.
