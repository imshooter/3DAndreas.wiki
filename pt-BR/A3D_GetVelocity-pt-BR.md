[English](A3D_GetVelocity) | [Español](A3D_GetVelocity-es) | **Português** | [Русский](A3D_GetVelocity-ru)

A velocidade de um objeto com física móvel.

```pawn
native bool:A3D_GetVelocity(Physic:physicid, &Float:vx, &Float:vy, &Float:vz);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `Physic:physicid` | Objeto com física a ler. |
| `&Float:vx` | Velocidade no eixo X, em metros por segundo. |
| `&Float:vy` | Velocidade no eixo Y, em metros por segundo. |
| `&Float:vz` | Velocidade no eixo Z, em metros por segundo. |

## Retorno

- `true` quando a velocidade foi escrita.
- `false` quando `physicid` não é um objeto com física móvel.

## Observações

A velocidade é a do centro de massa. Um objeto parado dá zeros.

## Exemplo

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

## Relacionadas

- [A3D_SetVelocity](A3D_SetVelocity-pt-BR): Define a velocidade de um objeto com física móvel e acorda ele.
- [A3D_GetSpeed](A3D_GetSpeed-pt-BR): A velocidade de um objeto com física móvel.
- [A3D_GetMoveAngle](A3D_GetMoveAngle-pt-BR): A direção em que um objeto com física móvel anda no chão, como um ângulo de orientação.
