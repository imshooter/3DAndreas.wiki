[English](A3D_GetSpeed) | [Español](A3D_GetSpeed-es) | **Português** | [Русский](A3D_GetSpeed-ru)

A velocidade de um objeto com física móvel.

```pawn
native Float:A3D_GetSpeed(Physic:physicid);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `Physic:physicid` | Objeto com física a ler. |

## Retorno

- A velocidade em metros por segundo.
- `0.0` quando `physicid` não é um objeto com física móvel.

## Observações

O comprimento da velocidade, em todos os eixos. A velocidade de um impacto é passada para a [A3D_OnCollided](A3D_OnCollided-pt-BR).

## Exemplo

```pawn
stock bool:IsShotHard(Physic:ball) {
    return A3D_GetSpeed(ball) > 15.0;
}
```

## Relacionadas

- [A3D_GetVelocity](A3D_GetVelocity-pt-BR): A velocidade de um objeto com física móvel.
- [A3D_GetMoveAngle](A3D_GetMoveAngle-pt-BR): A direção em que um objeto com física móvel anda no chão, como um ângulo de orientação.
- [A3D_OnCollided](A3D_OnCollided-pt-BR): Um objeto com física móvel bateu em algo mais rápido que a velocidade de colisão dele.
