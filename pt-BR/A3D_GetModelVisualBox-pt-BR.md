[English](A3D_GetModelVisualBox) | [Español](A3D_GetModelVisualBox-es) | **Português** | [Русский](A3D_GetModelVisualBox-ru)

Acha a caixa que contém um modelo do jeito que o jogo desenha, em volta da posição dele.

A caixa contém o que o arquivo do modelo desenha, e não a colisão, que pode ir bem além disso. As armas, que não têm colisão, também têm uma.

```pawn
native bool:A3D_GetModelVisualBox(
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
| `modelid` | Modelo a ler, incluindo modelos personalizados. |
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
- `false` quando o banco de dados não sabe como o modelo é desenhado ou a rotação não é finita.

## Observações

A caixa vem da envoltória convexa do que o arquivo .dff do modelo desenha, que o `world.db` guarda a partir da versão 3, sem as partes danificadas e sem o clarão do tiro das armas.

Com uma rotação, a caixa se ajusta ao modelo desenhado já girado. Já a [A3D_GetModelBoundingBox](A3D_GetModelBoundingBox-pt-BR) gira a caixa da colisão, e essa caixa cresce a cada ângulo. `minZ` é quanto o modelo desce abaixo da posição dele: um objeto colocado `-minZ` acima de um piso fica apoiado nele, em pé ou deitado.

A caixa de colisão de um modelo muitas vezes vai além do que ele desenha. Colocado por ela, uma palmeira no vaso do jogo flutua um metro acima do chão e o pé de uma televisão some dentro dele. Colocado por esta caixa, cada um fica no chão. Modelos personalizados adicionados com `AddSimpleModel` leem o desenho do próprio arquivo .dff na primeira vez que uma native pede por eles. Um banco de dados de uma versão anterior não tem o desenho dos modelos do jogo, e a native retorna `false` para eles.

## Exemplo

Deita uma arma de lado no chão embaixo de um ponto.

```pawn
stock LayWeapon(modelid, Float:x, Float:y, Float:groundZ) {
    new
        Float:minX,
        Float:minY,
        Float:minZ,
        Float:maxX,
        Float:maxY,
        Float:maxZ
    ;

    if (!A3D_GetModelVisualBox(modelid, minX, minY, minZ, maxX, maxY, maxZ, 90.0, 0.0, 0.0)) {
        return INVALID_OBJECT_ID;
    }

    return CreateObject(modelid, x, y, groundZ - minZ, 90.0, 0.0, 0.0);
}
```

## Relacionadas

- [A3D_GetModelRestRotation](A3D_GetModelRestRotation-pt-BR): Acha como um modelo, do jeito que o jogo desenha, fica apoiado num chão plano quando é colocado ali com uma rotação, como uma arma deitada de lado que fica deitada ao longo do comprimento.
- [A3D_SweepModel](A3D_SweepModel-pt-BR): Move um modelo, do jeito que o jogo desenha, ao longo de um segmento e acha onde ele encosta em algo primeiro, como um item abaixado até ficar apoiado numa mesa ou no chão.
- [A3D_GetModelBoundingBox](A3D_GetModelBoundingBox-pt-BR): Acha a caixa que contém um modelo, em volta da posição dele.
