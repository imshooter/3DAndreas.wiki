[English](A3D_GetModelRestRotation) | [Español](A3D_GetModelRestRotation-es) | **Português** | [Русский](A3D_GetModelRestRotation-ru)

Acha como um modelo, do jeito que o jogo desenha, fica apoiado num chão plano quando é colocado ali com uma rotação, como uma arma deitada de lado que fica deitada ao longo do comprimento.

```pawn
native bool:A3D_GetModelRestRotation(
    modelid,
    Float:rx,
    Float:ry,
    Float:rz,
    &Float:restX,
    &Float:restY,
    &Float:restZ
);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `modelid` | Modelo a deitar, incluindo modelos personalizados. |
| `Float:rx` | Rotação com que ele é colocado, no eixo X. |
| `Float:ry` | Rotação no eixo Y. |
| `Float:rz` | Rotação no eixo Z. |
| `&Float:restX` | Rotação com que ele fica apoiado, no eixo X. |
| `&Float:restY` | Rotação no eixo Y. |
| `&Float:restZ` | Rotação no eixo Z. |

## Retorno

- `true` quando a rotação foi escrita.
- `false` quando o banco de dados não sabe como o modelo é desenhado ou a rotação não é finita.

## Observações

Uma rotação escolhe de que lado o modelo fica, mas nenhum modelo do jogo é desenhado totalmente reto. Uma arma deitada de lado com um quarto de volta no eixo X fica apoiada na ponta do cano, com a coronha no ar. Esta native leva a rotação ao repouso. Para isso, ela olha a envoltória convexa do modelo desenhado e fica com as faces em que ele pode se apoiar, ou seja, as que têm o centro de massa em cima delas. Dessas, ela pega a face mais perto do fundo do modelo girado e deixa ela na horizontal com a menor rotação possível. A AK-47 deitada desse jeito gira 7 graus e vai de 13 para 5 centímetros de altura.

O lado em que o modelo fica e a direção para onde ele aponta continuam como foram dados, e um modelo com fundo plano, como uma caixa, mantém a rotação. Um modelo sem volume, como uma placa plana, mantém a rotação que recebe. O repouso é para chão plano. Numa rampa, combine com a inclinação do chão da [A3D_GetSurfaceRotation](A3D_GetSurfaceRotation-pt-BR) usando a [A3D_GetOffsetRotation](A3D_GetOffsetRotation-pt-BR). Leva de 0,5 a 1 microssegundo.

## Exemplo

Deita uma arma no chão embaixo de um ponto, ao longo do comprimento.

```pawn
stock LayGun(modelid, Float:x, Float:y, Float:groundZ, Float:angle) {
    new
        Float:rx,
        Float:ry,
        Float:rz,
        Float:minX,
        Float:minY,
        Float:minZ,
        Float:maxX,
        Float:maxY,
        Float:maxZ
    ;

    if (!A3D_GetModelRestRotation(modelid, 90.0, 0.0, angle, rx, ry, rz)) {
        return INVALID_OBJECT_ID;
    }

    A3D_GetModelVisualBox(modelid, minX, minY, minZ, maxX, maxY, maxZ, rx, ry, rz);

    return CreateObject(modelid, x, y, groundZ - minZ, rx, ry, rz);
}
```

## Relacionadas

- [A3D_GetModelVisualBox](A3D_GetModelVisualBox-pt-BR): Acha a caixa que contém um modelo do jeito que o jogo desenha, em volta da posição dele.
- [A3D_SweepModel](A3D_SweepModel-pt-BR): Move um modelo, do jeito que o jogo desenha, ao longo de um segmento e acha onde ele encosta em algo primeiro, como um item abaixado até ficar apoiado numa mesa ou no chão.
- [A3D_GetSurfaceRotation](A3D_GetSurfaceRotation-pt-BR): Acha a rotação que apoia um objeto numa superfície, como um caixote numa rampa.
