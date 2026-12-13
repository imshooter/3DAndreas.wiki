[English](A3D_GetPositionOffset) | [Español](A3D_GetPositionOffset-es) | **Português** | [Русский](A3D_GetPositionOffset-ru)

Acha onde um ponto do mundo fica em relação a um objeto, o inverso da `A3D_GetOffsetPosition`.

```pawn
native bool:A3D_GetPositionOffset(
    Float:x,
    Float:y,
    Float:z,
    Float:rx,
    Float:ry,
    Float:rz,
    Float:worldX,
    Float:worldY,
    Float:worldZ,
    &Float:offsetX,
    &Float:offsetY,
    &Float:offsetZ
);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `Float:x` | Posição do objeto no eixo X. |
| `Float:y` | Posição no eixo Y. |
| `Float:z` | Posição no eixo Z. |
| `Float:rx` | Rotação do objeto no eixo X. |
| `Float:ry` | Rotação no eixo Y. |
| `Float:rz` | Rotação no eixo Z. |
| `Float:worldX` | Ponto do mundo no eixo X. |
| `Float:worldY` | Ponto no eixo Y. |
| `Float:worldZ` | Ponto no eixo Z. |
| `&Float:offsetX` | Deslocamento ao longo do eixo X do objeto. |
| `&Float:offsetY` | Deslocamento ao longo do eixo Y dele. |
| `&Float:offsetZ` | Deslocamento ao longo do eixo Z dele. |

## Retorno

- `true` quando o deslocamento foi escrito.

## Observações

O inverso da [A3D_GetOffsetPosition](A3D_GetOffsetPosition-pt-BR): onde um ponto do mundo fica ao longo dos eixos de um objeto.

## Exemplo

Diz se um jogador está na frente de um caixa eletrônico, olhando para a tela.

```pawn
stock bool:IsAtCashMachine(playerid, Float:x, Float:y, Float:z, Float:angle) {
    new
        Float:playerX,
        Float:playerY,
        Float:playerZ,
        Float:offsetX,
        Float:offsetY,
        Float:offsetZ
    ;

    GetPlayerPos(playerid, playerX, playerY, playerZ);
    A3D_GetPositionOffset(
        x,
        y,
        z,

        0.0,
        0.0,
        angle,

        playerX,
        playerY,
        playerZ,

        offsetX,
        offsetY,
        offsetZ
    );

    return offsetY > 0.3 && offsetY < 1.5 && floatabs(offsetX) < 0.5;
}
```

## Relacionadas

- [A3D_GetOffsetPosition](A3D_GetOffsetPosition-pt-BR): Acha onde fica no mundo um ponto dado em relação a um objeto, como um lugar em cima de uma mesa ou o fim de uma rampa.
- [A3D_GetVehiclePositionOffset](A3D_GetVehiclePositionOffset-pt-BR): Acha onde um ponto do mundo fica em relação a um veículo, como para saber se um jogador está atrás dele.
