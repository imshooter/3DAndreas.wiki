[English](A3D_SetRollingFriction) | [Español](A3D_SetRollingFriction-es) | **Português** | [Русский](A3D_SetRollingFriction-ru)

Freia um objeto com física móvel numa quantidade constante, como uma bola rolando no pano.

Só a velocidade ao longo do chão é reduzida. Isso soma com o atrito e com o amortecimento.

```pawn
native bool:A3D_SetRollingFriction(Physic:physicid, Float:deceleration);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `Physic:physicid` | Objeto com física a mudar. |
| `Float:deceleration` | Velocidade perdida por segundo, em metros por segundo ao quadrado. Começa em `0.0`. |

## Retorno

- `true` quando o atrito foi definido.
- `false` quando `physicid` não é um objeto com física móvel ou `deceleration` é negativo.

## Observações

O atrito de um contato só resiste ao deslizamento. Uma bola que rola sem escorregar continua rolando para sempre, a não ser que algo freie ela, e o amortecimento freia muito mais as bolas rápidas que as lentas. Um atrito de rolagem tira a mesma velocidade a cada segundo, como uma bola no pano ou na grama, que rola um pouco e depois para.

Só a velocidade ao longo do chão é reduzida, e o giro junto. Ele também age enquanto o objeto voa, então serve para objetos que ficam no chão.

## Exemplo

Uma bola de sinuca que para depois de alguns segundos rolando.

```pawn
stock Physic:CreatePoolBall(modelid, Float:x, Float:y, Float:z) {
    new const
        Physic:ball = A3D_CreateSphere(modelid, 0.04, x, y, z, 0.17)
    ;

    A3D_SetRollingFriction(ball, 0.3);
    A3D_SetPlanar(ball);
    A3D_SetSyncError(ball, 0.02);

    return ball;
}
```

## Relacionadas

- [A3D_SetFriction](A3D_SetFriction-pt-BR): Define o quanto um objeto com física agarra no que encosta.
- [A3D_SetDamping](A3D_SetDamping-pt-BR): Define a rapidez com que um objeto com física móvel perde velocidade e giro sozinho.
- [A3D_SetPlanar](A3D_SetPlanar-pt-BR): Mantém um objeto com física móvel na altura dele, para que só se mova pelo chão.
