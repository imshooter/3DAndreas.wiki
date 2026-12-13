[English](A3D_SetPosition) | [Español](A3D_SetPosition-es) | **Português** | [Русский](A3D_SetPosition-ru)

Leva um objeto com física para um lugar novo na hora.

Objetos com física apoiados nele acordam e caem.

```pawn
native bool:A3D_SetPosition(Physic:physicid, Float:x, Float:y, Float:z);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `Physic:physicid` | Objeto com física a mover. |
| `Float:x` | Posição no eixo X. |
| `Float:y` | Posição no eixo Y. |
| `Float:z` | Posição no eixo Z. |

## Retorno

- `true` quando ele foi movido.
- `false` quando `physicid` não é um objeto com física.

## Observações

O objeto pula para o lugar novo e os jogadores veem ele lá na hora, sem movimento no meio. A velocidade e o giro dele continuam, então uma bola colocada de volta no lugar continua rolando, a não ser que a [A3D_SetVelocity](A3D_SetVelocity-pt-BR) pare ela.

Um objeto móvel acorda. Um objeto estático ou uma zona se movem sem acordar o que está em cima deles, então mova eles só onde não há nada apoiado.

## Exemplo

Coloca uma bola de volta no lugar, parada.

```pawn
stock ResetBall(Physic:ball, Float:x, Float:y, Float:z) {
    A3D_SetPosition(ball, x, y, z);
    A3D_SetVelocity(ball, 0.0, 0.0, 0.0);
}
```

## Relacionadas

- [A3D_GetPosition](A3D_GetPosition-pt-BR): A posição de um objeto com física.
- [A3D_SetRotation](A3D_SetRotation-pt-BR): Gira um objeto com física para uma rotação nova na hora.
- [A3D_SetVelocity](A3D_SetVelocity-pt-BR): Define a velocidade de um objeto com física móvel e acorda ele.
