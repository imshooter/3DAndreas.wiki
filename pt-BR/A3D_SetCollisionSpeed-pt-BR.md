[English](A3D_SetCollisionSpeed) | [Español](A3D_SetCollisionSpeed-es) | **Português** | [Русский](A3D_SetCollisionSpeed-ru)

Define o impacto mais lento de um objeto com física móvel que chama a `A3D_OnCollided`.

```pawn
native bool:A3D_SetCollisionSpeed(Physic:physicid, Float:speed);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `Physic:physicid` | Objeto com física a mudar. |
| `Float:speed` | Velocidade em metros por segundo. Começa em `3dandreas.collision_speed`. |

## Retorno

- `true` quando a velocidade foi definida.
- `false` quando `physicid` não é um objeto com física móvel ou `speed` é negativo.

## Observações

A velocidade de um impacto é a velocidade com que os dois corpos se aproximam ao longo da linha do contato. Uma bola rolando no chão tem velocidade de impacto perto de zero, e uma que cai nele tem a velocidade da queda. Com `0.0`, a [A3D_OnCollided](A3D_OnCollided-pt-BR) é chamada em todo contato novo em que os corpos se aproximam.

## Exemplo

Avisa só das batidas fortes de uma bola de demolição.

```pawn
stock Physic:CreateWreckingBall(Float:x, Float:y, Float:z) {
    new const
        Physic:ball = A3D_CreateSphere(-1, 1.0, x, y, z, 500.0)
    ;

    A3D_SetCollisionSpeed(ball, 4.0);

    return ball;
}
```

## Relacionadas

- [A3D_OnCollided](A3D_OnCollided-pt-BR): Um objeto com física móvel bateu em algo mais rápido que a velocidade de colisão dele.
- [A3D_SetCollisions](A3D_SetCollisions-pt-BR): Escolhe com o que um objeto com física móvel colide.
