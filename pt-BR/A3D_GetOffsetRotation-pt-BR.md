[English](A3D_GetOffsetRotation) | [Español](A3D_GetOffsetRotation-es) | **Português** | [Русский](A3D_GetOffsetRotation-ru)

Acha a rotação no mundo de algo girado em relação a um objeto, como um objeto preso a outro.

```pawn
native bool:A3D_GetOffsetRotation(
    Float:rx,
    Float:ry,
    Float:rz,
    Float:offsetRX,
    Float:offsetRY,
    Float:offsetRZ,
    &Float:worldRX,
    &Float:worldRY,
    &Float:worldRZ
);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `Float:rx` | Rotação do objeto no eixo X. |
| `Float:ry` | Rotação no eixo Y. |
| `Float:rz` | Rotação no eixo Z. |
| `Float:offsetRX` | Rotação em relação ao objeto, no eixo X. |
| `Float:offsetRY` | Rotação relativa no eixo Y. |
| `Float:offsetRZ` | Rotação relativa no eixo Z. |
| `&Float:worldRX` | Rotação no mundo, no eixo X. |
| `&Float:worldRY` | Rotação no eixo Y. |
| `&Float:worldRZ` | Rotação no eixo Z. |

## Retorno

- `true` quando a rotação foi escrita.

## Observações

A rotação relativa é aplicada no referencial do objeto, do jeito que um objeto preso gira junto com aquilo em que está preso. Junto com a [A3D_GetOffsetPosition](A3D_GetOffsetPosition-pt-BR), ela coloca um objeto em cima de outro sem prender.

## Exemplo

Empilha um caixote em cima de outro, girado um quarto de volta, seja qual for o giro do caixote de baixo.

```pawn
stock StackCrate(Float:x, Float:y, Float:z, Float:rx, Float:ry, Float:rz) {
    new
        Float:topX,
        Float:topY,
        Float:topZ,
        Float:topRX,
        Float:topRY,
        Float:topRZ
    ;

    A3D_GetOffsetPosition(x, y, z, rx, ry, rz, 0.0, 0.0, 0.7, topX, topY, topZ);
    A3D_GetOffsetRotation(rx, ry, rz, 0.0, 0.0, 90.0, topRX, topRY, topRZ);

    return CreateObject(1271, topX, topY, topZ, topRX, topRY, topRZ);
}
```

## Relacionadas

- [A3D_GetOffsetPosition](A3D_GetOffsetPosition-pt-BR): Acha onde fica no mundo um ponto dado em relação a um objeto, como um lugar em cima de uma mesa ou o fim de uma rampa.
- [A3D_GetLookRotation](A3D_GetLookRotation-pt-BR): Acha a rotação que vira a frente de um objeto, o eixo Y dele, para um ponto, como uma câmera ou uma torre.
