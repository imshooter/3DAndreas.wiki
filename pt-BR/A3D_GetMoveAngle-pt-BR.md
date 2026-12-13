[English](A3D_GetMoveAngle) | [Español](A3D_GetMoveAngle-es) | **Português** | [Русский](A3D_GetMoveAngle-ru)

A direção em que um objeto com física móvel anda no chão, como um ângulo de orientação.

```pawn
native Float:A3D_GetMoveAngle(Physic:physicid);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `Physic:physicid` | Objeto com física a ler. |

## Retorno

- O ângulo em graus, `0.0` para o norte e crescendo para o oeste.
- `0.0` quando `physicid` não é um objeto com física móvel.

## Observações

O ângulo segue a convenção do `GetPlayerFacingAngle`: `0.0` ao norte, `90.0` ao oeste, `180.0` ao sul e `270.0` ao leste. A velocidade vertical fica de fora. Um objeto que se move reto para cima ou para baixo, ou que está parado, dá `0.0`.

## Exemplo

Vira um ator goleiro para o lado de onde a bola vem.

```pawn
stock FaceBall(actorid, Physic:ball) {
    if (A3D_GetSpeed(ball) < 1.0) {
        return;
    }

    SetActorFacingAngle(actorid, A3D_GetMoveAngle(ball) + 180.0);
}
```

## Relacionadas

- [A3D_GetVelocity](A3D_GetVelocity-pt-BR): A velocidade de um objeto com física móvel.
- [A3D_GetSpeed](A3D_GetSpeed-pt-BR): A velocidade de um objeto com física móvel.
