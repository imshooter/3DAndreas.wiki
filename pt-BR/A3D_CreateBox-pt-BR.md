[English](A3D_CreateBox) | [Español](A3D_CreateBox-es) | **Português** | [Русский](A3D_CreateBox-ru)

Cria um objeto com física móvel em forma de caixa.

```pawn
native Physic:A3D_CreateBox(
    modelid,
    Float:sizeX,
    Float:sizeY,
    Float:sizeZ,
    Float:x,
    Float:y,
    Float:z,
    Float:rx = 0.0,
    Float:ry = 0.0,
    Float:rz = 0.0,
    Float:mass = 1.0,
    worldid = -1,
    interiorid = -1
);
```

## Parâmetros

| Parâmetro | Descrição | Padrão |
| --- | --- | --- |
| `modelid` | Modelo mostrado, ou `-1` para nenhum. |  |
| `Float:sizeX` | Tamanho no eixo X. |  |
| `Float:sizeY` | Tamanho no eixo Y. |  |
| `Float:sizeZ` | Tamanho no eixo Z. |  |
| `Float:x` | Posição no eixo X. |  |
| `Float:y` | Posição no eixo Y. |  |
| `Float:z` | Posição no eixo Z. |  |
| `Float:rx` | Rotação no eixo X. | `0.0` |
| `Float:ry` | Rotação no eixo Y. | `0.0` |
| `Float:rz` | Rotação no eixo Z. | `0.0` |
| `Float:mass` | Massa em quilos. | `1.0` |
| `worldid` | Mundo virtual em que ele colide, ou `-1` para todos os mundos. | `-1` |
| `interiorid` | Interior a que ele pertence, ou `-1` para todos os interiores. | `-1` |

## Retorno

- O objeto com física.
- `INVALID_PHYSIC_ID` quando um tamanho não é positivo ou o mundo está cheio.

## Observações

Os tamanhos são comprimentos inteiros ao longo dos eixos da caixa, não metades. A caixa fica centralizada na posição, enquanto um modelo é desenhado em volta da própria origem. Um modelo cuja colisão não fica centralizada na origem, como um com a origem embaixo, encaixa melhor com a [A3D_CreateObject](A3D_CreateObject-pt-BR).

Uma caixa custa menos que um objeto em forma de modelo, e desliza e tomba do mesmo jeito. A superfície de uma caixa é `0`. O resto funciona como na [A3D_CreateObject](A3D_CreateObject-pt-BR).

## Exemplo

Cria uma caixa do tamanho de um modelo, a partir da caixa que o jogo dá para ele.

```pawn
stock Physic:CreateModelBox(modelid, Float:x, Float:y, Float:z, Float:angle, Float:mass) {
    new
        Float:minX,
        Float:minY,
        Float:minZ,
        Float:maxX,
        Float:maxY,
        Float:maxZ
    ;

    if (!A3D_GetModelBoundingBox(modelid, minX, minY, minZ, maxX, maxY, maxZ)) {
        return INVALID_PHYSIC_ID;
    }

    return A3D_CreateBox(
        modelid,

        maxX - minX,
        maxY - minY,
        maxZ - minZ,

        x,
        y,
        z,

        0.0,
        0.0,
        angle,
        mass
    );
}
```

## Relacionadas

- [A3D_CreateObject](A3D_CreateObject-pt-BR): Cria um objeto com física móvel com a forma da colisão de um modelo, ou como o `models.json` descreve o modelo.
- [A3D_CreateSphere](A3D_CreateSphere-pt-BR): Cria um objeto com física móvel em forma de esfera.
- [A3D_GetModelBoundingBox](A3D_GetModelBoundingBox-pt-BR): Acha a caixa que contém um modelo, em volta da posição dele.
- [A3D_CreateStaticBox](A3D_CreateStaticBox-pt-BR): Cria uma caixa invisível que nunca se move, como uma parede ou um piso.
