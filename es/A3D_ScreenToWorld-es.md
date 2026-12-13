[English](A3D_ScreenToWorld) | **Español** | [Português](A3D_ScreenToWorld-pt-BR) | [Русский](A3D_ScreenToWorld-ru)

Encuentra la dirección hacia la que mira un punto de la pantalla de un jugador, desde la posición de su cámara.

```pawn
native bool:A3D_ScreenToWorld(
    playerid,
    Float:screenX,
    Float:screenY,
    &Float:directionX,
    &Float:directionY,
    &Float:directionZ
);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `playerid` | Jugador dueño de la pantalla. |
| `Float:screenX` | Punto en horizontal sobre la pantalla. |
| `Float:screenY` | Punto en vertical sobre la pantalla. |
| `&Float:directionX` | Dirección en el eje X, de un metro de largo. |
| `&Float:directionY` | Dirección en el eje Y. |
| `&Float:directionZ` | Dirección en el eje Z. |

## Devuelve

- `true` si se escribió la dirección.
- `false` si el jugador todavía no envió una cámara.

## Observaciones

La dirección sale de la cámara del jugador, que da `GetPlayerCameraPos`. El centro de la pantalla, `320.0` y `224.0`, da la dirección a la que mira la cámara. Un punto fuera de la pantalla da una dirección fuera de la vista.

[A3D_GetScreenTarget](A3D_GetScreenTarget-es) sigue la dirección hasta lo que encuentra. Esta native da la dirección para otros usos, como un barrido o un lanzamiento.

## Ejemplo

Lanza una pelota hacia un punto de la pantalla.

```pawn
stock ThrowTowards(playerid, Float:screenX, Float:screenY) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:directionX,
        Float:directionY,
        Float:directionZ,
        Physic:ball
    ;

    if (!A3D_ScreenToWorld(playerid, screenX, screenY, directionX, directionY, directionZ)) {
        return;
    }

    GetPlayerPos(playerid, x, y, z);
    ball = A3D_CreateSphere(
        1598,
        0.3,

        x + directionX,
        y + directionY,
        z + 0.6,

        0.5,
        GetPlayerVirtualWorld(playerid)
    );
    A3D_SetVelocity(ball, directionX * 15.0, directionY * 15.0, directionZ * 15.0);
}
```

## Relacionado

- [A3D_GetScreenTarget](A3D_GetScreenTarget-es): Encuentra qué muestra un punto de la pantalla de un jugador, como el lugar donde hizo clic en una cuadrícula de text draws.
- [A3D_WorldToScreen](A3D_WorldToScreen-es): Encuentra dónde aparece un punto del mundo en la pantalla de un jugador.
