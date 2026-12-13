[English](A3D_GetVehiclePositionOffset) | [Español](A3D_GetVehiclePositionOffset-es) | **Português** | [Русский](A3D_GetVehiclePositionOffset-ru)

Acha onde um ponto do mundo fica em relação a um veículo, como para saber se um jogador está atrás dele.

```pawn
native bool:A3D_GetVehiclePositionOffset(
    vehicleid,
    Float:x,
    Float:y,
    Float:z,
    &Float:offsetX,
    &Float:offsetY,
    &Float:offsetZ
);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `vehicleid` | Veículo a partir do qual medir. |
| `Float:x` | Ponto do mundo no eixo X. |
| `Float:y` | Ponto no eixo Y. |
| `Float:z` | Ponto no eixo Z. |
| `&Float:offsetX` | Deslocamento ao longo do eixo X do veículo, positivo para a direita dele. |
| `&Float:offsetY` | Deslocamento ao longo do eixo Y dele, positivo para a frente. |
| `&Float:offsetZ` | Deslocamento ao longo do eixo Z dele, positivo para cima. |

## Retorno

- `true` quando o deslocamento foi escrito.
- `false` quando esse veículo não existe.

## Observações

O inverso da [A3D_GetVehicleOffsetPosition](A3D_GetVehicleOffsetPosition-pt-BR). O sinal de cada parte diz o lado: um Y negativo fica atrás do centro e um X negativo, à esquerda.

## Exemplo

Diz se um jogador está atrás de um veículo, perto dele.

```pawn
stock bool:IsBehindVehicle(playerid, vehicleid) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:offsetX,
        Float:offsetY,
        Float:offsetZ,
        Float:sizeX,
        Float:sizeY,
        Float:sizeZ
    ;

    GetPlayerPos(playerid, x, y, z);

    if (!A3D_GetVehiclePositionOffset(vehicleid, x, y, z, offsetX, offsetY, offsetZ)) {
        return false;
    }

    GetVehicleModelInfo(GetVehicleModel(vehicleid), VEHICLE_MODEL_INFO_SIZE, sizeX, sizeY, sizeZ);

    return offsetY < -sizeY / 2.0
        && offsetY > -sizeY / 2.0 - 1.5
        && floatabs(offsetX) < sizeX / 2.0;
}
```

## Relacionadas

- [A3D_GetVehicleOffsetPosition](A3D_GetVehicleOffsetPosition-pt-BR): Acha onde fica no mundo um ponto dado em relação a um veículo, do jeito que ele está e está inclinado agora.
- [A3D_GetPositionOffset](A3D_GetPositionOffset-pt-BR): Acha onde um ponto do mundo fica em relação a um objeto, o inverso da `A3D_GetOffsetPosition`.
