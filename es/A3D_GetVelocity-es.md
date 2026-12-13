[English](A3D_GetVelocity) | **Español** | [Português](A3D_GetVelocity-pt-BR) | [Русский](A3D_GetVelocity-ru)

La velocidad de un objeto con física móvil.

```pawn
native bool:A3D_GetVelocity(Physic:physicid, &Float:vx, &Float:vy, &Float:vz);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `Physic:physicid` | Objeto con física que se lee. |
| `&Float:vx` | Velocidad en el eje X, en metros por segundo. |
| `&Float:vy` | Velocidad en el eje Y, en metros por segundo. |
| `&Float:vz` | Velocidad en el eje Z, en metros por segundo. |

## Devuelve

- `true` si se escribió la velocidad.
- `false` si `physicid` no es un objeto con física móvil.

## Observaciones

La velocidad es la del centro de masa. Un objeto en reposo da ceros.

## Ejemplo

```pawn
stock bool:IsFalling(Physic:physicid) {
    new
        Float:vx,
        Float:vy,
        Float:vz
    ;

    if (!A3D_GetVelocity(physicid, vx, vy, vz)) {
        return false;
    }

    return vz < -1.0;
}
```

## Relacionado

- [A3D_SetVelocity](A3D_SetVelocity-es): Fija la velocidad de un objeto con física móvil y lo despierta.
- [A3D_GetSpeed](A3D_GetSpeed-es): La velocidad de un objeto con física móvil.
- [A3D_GetMoveAngle](A3D_GetMoveAngle-es): La dirección en la que avanza sobre el suelo un objeto con física móvil, como ángulo de orientación.
