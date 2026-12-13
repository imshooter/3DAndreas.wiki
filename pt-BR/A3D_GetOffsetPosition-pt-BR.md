[English](A3D_GetOffsetPosition) | [Español](A3D_GetOffsetPosition-es) | **Português** | [Русский](A3D_GetOffsetPosition-ru)

Acha onde fica no mundo um ponto dado em relação a um objeto, como um lugar em cima de uma mesa ou o fim de uma rampa.

O deslocamento segue os eixos do objeto, que giram com ele.

```pawn
native bool:A3D_GetOffsetPosition(
    Float:x,
    Float:y,
    Float:z,
    Float:rx,
    Float:ry,
    Float:rz,
    Float:offsetX,
    Float:offsetY,
    Float:offsetZ,
    &Float:worldX,
    &Float:worldY,
    &Float:worldZ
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
| `Float:offsetX` | Deslocamento ao longo do eixo X do objeto. |
| `Float:offsetY` | Deslocamento ao longo do eixo Y dele. |
| `Float:offsetZ` | Deslocamento ao longo do eixo Z dele. |
| `&Float:worldX` | O ponto no mundo, no eixo X. |
| `&Float:worldY` | O ponto no eixo Y. |
| `&Float:worldZ` | O ponto no eixo Z. |

## Retorno

- `true` quando o ponto foi escrito.

## Observações

O deslocamento é dado ao longo dos eixos do objeto, que giram com ele: X para a direita dele, Y para a frente e Z para cima, como um objeto sem rotação tem. O resultado é o lugar no mundo, o mesmo que o `AttachObjectToObject` usaria para esse deslocamento.

## Exemplo

Coloca quatro cadeiras em volta de uma mesa, seja qual for o giro da mesa.

```pawn
stock SeatChairs(Float:x, Float:y, Float:z, Float:angle) {
    static const Float:gSeats[4][2] = {
        { 0.0, 1.0 },
        { 0.0, -1.0 },
        { 1.0, 0.0 },
        { -1.0, 0.0 }
    };

    new
        Float:seatX,
        Float:seatY,
        Float:seatZ
    ;

    for (new i; i != sizeof (gSeats); ++i) {
        A3D_GetOffsetPosition(
            x,
            y,
            z,

            0.0,
            0.0,
            angle,
            gSeats[i][0],
            gSeats[i][1],
            0.0,

            seatX,
            seatY,
            seatZ
        );
        CreateObject(1720, seatX, seatY, seatZ, 0.0, 0.0, angle);
    }
}
```

## Relacionadas

- [A3D_GetPositionOffset](A3D_GetPositionOffset-pt-BR): Acha onde um ponto do mundo fica em relação a um objeto, o inverso da `A3D_GetOffsetPosition`.
- [A3D_GetOffsetRotation](A3D_GetOffsetRotation-pt-BR): Acha a rotação no mundo de algo girado em relação a um objeto, como um objeto preso a outro.
- [A3D_GetVehicleOffsetPosition](A3D_GetVehicleOffsetPosition-pt-BR): Acha onde fica no mundo um ponto dado em relação a um veículo, do jeito que ele está e está inclinado agora.
