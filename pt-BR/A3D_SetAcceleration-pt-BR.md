[English](A3D_SetAcceleration) | [Español](A3D_SetAcceleration-es) | **Português** | [Русский](A3D_SetAcceleration-ru)

Empurra um objeto com física móvel com uma aceleração constante até ela ser zerada.

```pawn
native bool:A3D_SetAcceleration(Physic:physicid, Float:ax, Float:ay, Float:az);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `Physic:physicid` | Objeto com física a empurrar. |
| `Float:ax` | Aceleração no eixo X, em metros por segundo ao quadrado. |
| `Float:ay` | Aceleração no eixo Y. |
| `Float:az` | Aceleração no eixo Z. |

## Retorno

- `true` quando a aceleração foi definida.
- `false` quando `physicid` não é um objeto com física móvel.

## Observações

A aceleração é aplicada a cada passo, por cima da gravidade, até ser definida como `0.0`, `0.0`, `0.0`. Ela age como uma força de massa vezes aceleração, então todo objeto chega à mesma aceleração, seja qual for a massa. Um objeto acelerado nunca fica em repouso.

Serve para vento, uma esteira ou um foguete.

## Exemplo

O vento leva um balão para o leste.

```pawn
stock Physic:LaunchBalloon(Float:x, Float:y, Float:z) {
    new const
        Physic:balloon = A3D_CreateSphere(-1, 0.4, x, y, z, 0.1)
    ;

    A3D_SetGravity(balloon, -0.5);
    A3D_SetAcceleration(balloon, 1.5, 0.0, 0.0);

    return balloon;
}
```

## Relacionadas

- [A3D_ApplyImpulse](A3D_ApplyImpulse-pt-BR): Empurra um objeto com física móvel pelo centro de massa.
- [A3D_SetGravity](A3D_SetGravity-pt-BR): Define com que força um objeto com física móvel cai.
- [A3D_SetVelocity](A3D_SetVelocity-pt-BR): Define a velocidade de um objeto com física móvel e acorda ele.
