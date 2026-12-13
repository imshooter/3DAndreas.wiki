[English](A3D_GetSpeed) | **Español** | [Português](A3D_GetSpeed-pt-BR) | [Русский](A3D_GetSpeed-ru)

La velocidad de un objeto con física móvil.

```pawn
native Float:A3D_GetSpeed(Physic:physicid);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `Physic:physicid` | Objeto con física que se lee. |

## Devuelve

- La velocidad en metros por segundo.
- `0.0` si `physicid` no es un objeto con física móvil.

## Observaciones

La longitud de la velocidad, en todos los ejes. La velocidad de un impacto se pasa a [A3D_OnCollided](A3D_OnCollided-es).

## Ejemplo

```pawn
stock bool:IsShotHard(Physic:ball) {
    return A3D_GetSpeed(ball) > 15.0;
}
```

## Relacionado

- [A3D_GetVelocity](A3D_GetVelocity-es): La velocidad de un objeto con física móvil.
- [A3D_GetMoveAngle](A3D_GetMoveAngle-es): La dirección en la que avanza sobre el suelo un objeto con física móvil, como ángulo de orientación.
- [A3D_OnCollided](A3D_OnCollided-es): Un objeto con física móvil golpeó algo más rápido que su velocidad de colisión.
