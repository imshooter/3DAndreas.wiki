[English](A3D_SetVelocity) | [Español](A3D_SetVelocity-es) | **Português** | [Русский](A3D_SetVelocity-ru)

Define a velocidade de um objeto com física móvel e acorda ele.

```pawn
native bool:A3D_SetVelocity(Physic:physicid, Float:vx, Float:vy, Float:vz);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `Physic:physicid` | Objeto com física a empurrar. |
| `Float:vx` | Velocidade no eixo X, em metros por segundo. |
| `Float:vy` | Velocidade no eixo Y, em metros por segundo. |
| `Float:vz` | Velocidade no eixo Z, em metros por segundo. |

## Retorno

- `true` quando a velocidade foi definida.
- `false` quando `physicid` não é um objeto com física móvel.

## Observações

A velocidade substitui a que o objeto tinha, seja qual for a massa. O giro continua. Para empurrar numa quantidade que depende da massa, use a [A3D_ApplyImpulse](A3D_ApplyImpulse-pt-BR).

## Exemplo

Chuta uma bola para longe de um jogador, rente ao chão e um pouco para cima.

```pawn
stock KickBall(playerid, Physic:ball, Float:speed) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:ballX,
        Float:ballY,
        Float:ballZ,
        Float:distance
    ;

    GetPlayerPos(playerid, x, y, z);

    if (!A3D_GetPosition(ball, ballX, ballY, ballZ)) {
        return;
    }

    distance = VectorSize(ballX - x, ballY - y, 0.0);

    if (distance == 0.0) {
        return;
    }

    A3D_SetVelocity(
        ball,
        (ballX - x) / distance * speed,
        (ballY - y) / distance * speed,
        speed * 0.3
    );
}
```

## Relacionadas

- [A3D_GetVelocity](A3D_GetVelocity-pt-BR): A velocidade de um objeto com física móvel.
- [A3D_ApplyImpulse](A3D_ApplyImpulse-pt-BR): Empurra um objeto com física móvel pelo centro de massa.
- [A3D_SetAcceleration](A3D_SetAcceleration-pt-BR): Empurra um objeto com física móvel com uma aceleração constante até ela ser zerada.
- [A3D_GetSpeed](A3D_GetSpeed-pt-BR): A velocidade de um objeto com física móvel.
