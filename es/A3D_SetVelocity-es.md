[English](A3D_SetVelocity) | **Español** | [Português](A3D_SetVelocity-pt-BR) | [Русский](A3D_SetVelocity-ru)

Fija la velocidad de un objeto con física móvil y lo despierta.

```pawn
native bool:A3D_SetVelocity(Physic:physicid, Float:vx, Float:vy, Float:vz);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `Physic:physicid` | Objeto con física que se empuja. |
| `Float:vx` | Velocidad en el eje X, en metros por segundo. |
| `Float:vy` | Velocidad en el eje Y, en metros por segundo. |
| `Float:vz` | Velocidad en el eje Z, en metros por segundo. |

## Devuelve

- `true` si se fijó la velocidad.
- `false` si `physicid` no es un objeto con física móvil.

## Observaciones

La velocidad reemplaza la que tenía el objeto, sea cual sea su masa. El giro se conserva. Para empujar en una cantidad que dependa de la masa, usa [A3D_ApplyImpulse](A3D_ApplyImpulse-es).

## Ejemplo

Patea una pelota lejos de un jugador, a ras del suelo y un poco hacia arriba.

```pawn
stock KickBall(playerid, Physic:ball, Float:speed) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:ballX,
        Float:ballY,
        Float:ballZ,
        Float:distance
    ;

    GetPlayerPos(playerid, x, y, z);

    if (!A3D_GetPosition(ball, ballX, ballY, ballZ)) {
        return;
    }

    distance = VectorSize(ballX - x, ballY - y, 0.0);

    if (distance == 0.0) {
        return;
    }

    A3D_SetVelocity(
        ball,
        (ballX - x) / distance * speed,
        (ballY - y) / distance * speed,
        speed * 0.3
    );
}
```

## Relacionado

- [A3D_GetVelocity](A3D_GetVelocity-es): La velocidad de un objeto con física móvil.
- [A3D_ApplyImpulse](A3D_ApplyImpulse-es): Empuja un objeto con física móvil a través de su centro de masa.
- [A3D_SetAcceleration](A3D_SetAcceleration-es): Empuja un objeto con física móvil con una aceleración constante hasta que se pone en cero.
- [A3D_GetSpeed](A3D_GetSpeed-es): La velocidad de un objeto con física móvil.
