[English](A3D_GetVehicleOffsetPosition) | [Español](A3D_GetVehicleOffsetPosition-es) | **Português** | [Русский](A3D_GetVehicleOffsetPosition-ru)

Acha onde fica no mundo um ponto dado em relação a um veículo, do jeito que ele está e está inclinado agora.

X aponta para a direita do veículo, Y para a frente e Z para cima.

```pawn
native bool:A3D_GetVehicleOffsetPosition(
    vehicleid,
    Float:offsetX,
    Float:offsetY,
    Float:offsetZ,
    &Float:x,
    &Float:y,
    &Float:z
);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `vehicleid` | Veículo a que o deslocamento pertence. |
| `Float:offsetX` | Deslocamento ao longo do eixo X do veículo. |
| `Float:offsetY` | Deslocamento ao longo do eixo Y dele. |
| `Float:offsetZ` | Deslocamento ao longo do eixo Z dele. |
| `&Float:x` | O ponto no mundo, no eixo X. |
| `&Float:y` | O ponto no eixo Y. |
| `&Float:z` | O ponto no eixo Z. |

## Retorno

- `true` quando o ponto foi escrito.
- `false` quando esse veículo não existe.

## Observações

O veículo é pego onde o servidor sabe que ele está agora, com toda a rotação dele, então o deslocamento acompanha o veículo nas rampas e quando ele capota. X aponta para a direita do veículo, Y para a frente e Z para cima, a partir do centro do modelo.

## Exemplo

Solta um caixote meio metro atrás do porta-malas de um veículo.

```pawn
stock DropBehind(vehicleid) {
    new
        Float:sizeX,
        Float:sizeY,
        Float:sizeZ,
        Float:x,
        Float:y,
        Float:z
    ;

    GetVehicleModelInfo(GetVehicleModel(vehicleid), VEHICLE_MODEL_INFO_SIZE, sizeX, sizeY, sizeZ);

    if (!A3D_GetVehicleOffsetPosition(vehicleid, 0.0, -sizeY / 2.0 - 0.5, 0.0, x, y, z)) {
        return;
    }

    A3D_CreateObject(1271, x, y, z, 0.0, 0.0, 0.0, 20.0);
}
```

## Relacionadas

- [A3D_GetVehiclePositionOffset](A3D_GetVehiclePositionOffset-pt-BR): Acha onde um ponto do mundo fica em relação a um veículo, como para saber se um jogador está atrás dele.
- [A3D_GetVehiclePartPosition](A3D_GetVehiclePartPosition-pt-BR): Acha onde uma peça de um veículo fica no mundo, como o porta-malas para um jogador abrir ou a tampa do tanque para abastecer.
- [A3D_GetOffsetPosition](A3D_GetOffsetPosition-pt-BR): Acha onde fica no mundo um ponto dado em relação a um objeto, como um lugar em cima de uma mesa ou o fim de uma rampa.
