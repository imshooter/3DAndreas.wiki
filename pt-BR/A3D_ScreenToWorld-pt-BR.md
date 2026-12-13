[English](A3D_ScreenToWorld) | [Español](A3D_ScreenToWorld-es) | **Português** | [Русский](A3D_ScreenToWorld-ru)

Acha a direção para onde um ponto da tela de um jogador aponta, a partir da posição da câmera dele.

```pawn
native bool:A3D_ScreenToWorld(
    playerid,
    Float:screenX,
    Float:screenY,
    &Float:directionX,
    &Float:directionY,
    &Float:directionZ
);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `playerid` | Jogador dono da tela. |
| `Float:screenX` | Ponto na horizontal da tela. |
| `Float:screenY` | Ponto na vertical da tela. |
| `&Float:directionX` | Direção no eixo X, com um metro de comprimento. |
| `&Float:directionY` | Direção no eixo Y. |
| `&Float:directionZ` | Direção no eixo Z. |

## Retorno

- `true` quando a direção foi escrita.
- `false` quando o jogador ainda não enviou uma câmera.

## Observações

A direção sai da câmera do jogador, que o `GetPlayerCameraPos` dá. O centro da tela, `320.0` e `224.0`, dá a direção para onde a câmera olha. Um ponto fora da tela dá uma direção fora da visão.

A [A3D_GetScreenTarget](A3D_GetScreenTarget-pt-BR) segue a direção até o que ela encontra. Esta native dá a direção para outros usos, como uma varredura ou um arremesso.

## Exemplo

Arremessa uma bola na direção de um ponto da tela.

```pawn
stock ThrowTowards(playerid, Float:screenX, Float:screenY) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:directionX,
        Float:directionY,
        Float:directionZ,
        Physic:ball
    ;

    if (!A3D_ScreenToWorld(playerid, screenX, screenY, directionX, directionY, directionZ)) {
        return;
    }

    GetPlayerPos(playerid, x, y, z);
    ball = A3D_CreateSphere(
        1598,
        0.3,

        x + directionX,
        y + directionY,
        z + 0.6,

        0.5,
        GetPlayerVirtualWorld(playerid)
    );
    A3D_SetVelocity(ball, directionX * 15.0, directionY * 15.0, directionZ * 15.0);
}
```

## Relacionadas

- [A3D_GetScreenTarget](A3D_GetScreenTarget-pt-BR): Acha o que um ponto da tela de um jogador mostra, como o lugar onde ele clicou numa grade de text draws.
- [A3D_WorldToScreen](A3D_WorldToScreen-pt-BR): Acha onde um ponto do mundo aparece na tela de um jogador.
