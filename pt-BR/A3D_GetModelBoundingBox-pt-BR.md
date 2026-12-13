[English](A3D_GetModelBoundingBox) | [Español](A3D_GetModelBoundingBox-es) | **Português** | [Русский](A3D_GetModelBoundingBox-ru)

Acha a caixa que contém um modelo, em volta da posição dele.

Modelos sem colisão, como plantas, ainda têm a caixa que o jogo dá para eles.

```pawn
native bool:A3D_GetModelBoundingBox(
    modelid,
    &Float:minX,
    &Float:minY,
    &Float:minZ,
    &Float:maxX,
    &Float:maxY,
    &Float:maxZ,
    Float:rx = 0.0,
    Float:ry = 0.0,
    Float:rz = 0.0
);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `modelid` | Modelo a ler. |
| `&Float:minX` | Canto mais baixo no eixo X. |
| `&Float:minY` | Canto mais baixo no eixo Y. |
| `&Float:minZ` | Canto mais baixo no eixo Z. |
| `&Float:maxX` | Canto mais alto no eixo X. |
| `&Float:maxY` | Canto mais alto no eixo Y. |
| `&Float:maxZ` | Canto mais alto no eixo Z. |
| `Float:rx` | Rotação do modelo no eixo X. O padrão é `0.0`. |
| `Float:ry` | Rotação do modelo no eixo Y. O padrão é `0.0`. |
| `Float:rz` | Rotação do modelo no eixo Z. O padrão é `0.0`. |

## Retorno

- `true` quando a caixa foi escrita.
- `false` quando o banco de dados não conhece o modelo ou a rotação não é finita.

## Observações

Os cantos são deslocamentos a partir da origem do modelo, como se ele estivesse em `0.0`, `0.0`, `0.0`. Com uma rotação, é a caixa que contém essa caixa girada: o espaço que o modelo ocupa como objeto colocado com essa rotação. `minZ` é quanto o modelo desce abaixo da origem, que é o que um script precisa para apoiar ele no chão.

O banco de dados conhece todos os modelos do jogo e os que o SA-MP adiciona. Modelos sem colisão, como a maioria das plantas, ainda têm a caixa que o jogo dá para eles.

## Exemplo

Empilha um modelo em cima de outro do mesmo tipo.

```pawn
stock StackModel(modelid, Float:x, Float:y, Float:z) {
    new
        Float:minX,
        Float:minY,
        Float:minZ,
        Float:maxX,
        Float:maxY,
        Float:maxZ
    ;

    if (!A3D_GetModelBoundingBox(modelid, minX, minY, minZ, maxX, maxY, maxZ)) {
        return INVALID_OBJECT_ID;
    }

    return CreateObject(modelid, x, y, z + maxZ - minZ, 0.0, 0.0, 0.0);
}
```

## Relacionadas

- [A3D_GetModelBoundingSphere](A3D_GetModelBoundingSphere-pt-BR): Acha a esfera que contém um modelo, em volta da posição dele.
- [A3D_CreateBox](A3D_CreateBox-pt-BR): Cria um objeto com física móvel em forma de caixa.
- [A3D_FindGround](A3D_FindGround-pt-BR): Acha o chão embaixo de um ponto.
