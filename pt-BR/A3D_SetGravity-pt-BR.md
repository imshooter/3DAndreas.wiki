[English](A3D_SetGravity) | [Español](A3D_SetGravity-es) | **Português** | [Русский](A3D_SetGravity-ru)

Define com que força um objeto com física móvel cai.

```pawn
native bool:A3D_SetGravity(Physic:physicid, Float:gravity);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `Physic:physicid` | Objeto com física a mudar. |
| `Float:gravity` | Gravidade em metros por segundo ao quadrado. Começa em `9.81`, e `0.0` flutua. |

## Retorno

- `true` quando a gravidade foi definida.
- `false` quando `physicid` não é um objeto com física móvel.

## Observações

Todo objeto móvel começa com a gravidade do jogo, `9.81`. Uma gravidade `0.0` faz um objeto flutuar como no espaço, e uma negativa faz ele subir como um balão. O amortecimento continua freando ele.

## Exemplo

```pawn
stock Physic:CreateFloatingBall(Float:x, Float:y, Float:z) {
    new const
        Physic:ball = A3D_CreateSphere(1598, 0.3, x, y, z, 0.5)
    ;

    A3D_SetGravity(ball, 0.0);

    return ball;
}
```

## Relacionadas

- [A3D_SetAcceleration](A3D_SetAcceleration-pt-BR): Empurra um objeto com física móvel com uma aceleração constante até ela ser zerada.
- [A3D_SetPlanar](A3D_SetPlanar-pt-BR): Mantém um objeto com física móvel na altura dele, para que só se mova pelo chão.
- [A3D_PredictTrajectory](A3D_PredictTrajectory-pt-BR): Acompanha algo arremessado, como uma granada, e acha onde ele cai primeiro.
