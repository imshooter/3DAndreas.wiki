[English](A3D_GetMoveAngle) | **Español** | [Português](A3D_GetMoveAngle-pt-BR) | [Русский](A3D_GetMoveAngle-ru)

La dirección en la que avanza sobre el suelo un objeto con física móvil, como ángulo de orientación.

```pawn
native Float:A3D_GetMoveAngle(Physic:physicid);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `Physic:physicid` | Objeto con física que se lee. |

## Devuelve

- El ángulo en grados, `0.0` hacia el norte y creciendo hacia el oeste.
- `0.0` si `physicid` no es un objeto con física móvil.

## Observaciones

El ángulo sigue la convención de `GetPlayerFacingAngle`: `0.0` al norte, `90.0` al oeste, `180.0` al sur y `270.0` al este. La velocidad vertical no cuenta. Un objeto que se mueve en línea recta hacia arriba o hacia abajo, o que no se mueve, da `0.0`.

## Ejemplo

Gira un actor portero hacia donde viene la pelota.

```pawn
stock FaceBall(actorid, Physic:ball) {
    if (A3D_GetSpeed(ball) < 1.0) {
        return;
    }

    SetActorFacingAngle(actorid, A3D_GetMoveAngle(ball) + 180.0);
}
```

## Relacionado

- [A3D_GetVelocity](A3D_GetVelocity-es): La velocidad de un objeto con física móvil.
- [A3D_GetSpeed](A3D_GetSpeed-es): La velocidad de un objeto con física móvil.
