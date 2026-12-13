[English](A3D_OverlapBox) | [Español](A3D_OverlapBox-es) | **Português** | [Русский](A3D_OverlapBox-ru)

Acha tudo o que uma caixa sobrepõe, como o espaço que um veículo ou um objeto precisa.

```pawn
native A3D_OverlapBox(
    Float:sizeX,
    Float:sizeY,
    Float:sizeZ,
    Float:x,
    Float:y,
    Float:z,
    Float:rx,
    Float:ry,
    Float:rz,
    A3D_HIT:types[],
    hitids[],
    size = sizeof (hitids),
    worldid = -1,
    A3D_COLLIDE:flags = A3D_COLLIDE_ALL,
    interiorid = -1
);
```

## Parâmetros

| Parâmetro | Descrição | Padrão |
| --- | --- | --- |
| `Float:sizeX` | Tamanho no eixo X. |  |
| `Float:sizeY` | Tamanho no eixo Y. |  |
| `Float:sizeZ` | Tamanho no eixo Z. |  |
| `Float:x` | Centro no eixo X. |  |
| `Float:y` | Centro no eixo Y. |  |
| `Float:z` | Centro no eixo Z. |  |
| `Float:rx` | Rotação no eixo X. |  |
| `Float:ry` | Rotação no eixo Y. |  |
| `Float:rz` | Rotação no eixo Z. |  |
| `A3D_HIT:types[]` | O que é cada coisa encontrada. |  |
| `hitids[]` | Qual é cada coisa encontrada, como o `hitid` da `A3D_RayCast`. |  |
| `size` | Espaço em cada array. | `sizeof (hitids)` |
| `worldid` | Mundo virtual onde procurar, ou `-1` para todos os mundos. | `-1` |
| `A3D_COLLIDE:flags` | O que pode ser encontrado. | `A3D_COLLIDE_ALL` |
| `interiorid` | Interior a que se aplica, ou `-1` para todos os interiores. | `-1` |

## Retorno

- A quantidade de coisas escritas.

## Observações

A caixa fica centralizada na posição e girada pela rotação, como um objeto. Uma caixa apoiada no chão sobrepõe o chão, então levante ela alguns centímetros ou deixe `A3D_COLLIDE_MAP` de fora dos flags quando o chão não importa. O resto funciona como na [A3D_OverlapSphere](A3D_OverlapSphere-pt-BR).

## Exemplo

Diz se uma vaga de estacionamento está livre antes de criar um veículo nela.

```pawn
stock bool:IsSpaceFree(modelid, Float:x, Float:y, Float:z, Float:angle) {
    new
        Float:sizeX,
        Float:sizeY,
        Float:sizeZ,
        A3D_HIT:types[1],
        hitids[1]
    ;

    GetVehicleModelInfo(modelid, VEHICLE_MODEL_INFO_SIZE, sizeX, sizeY, sizeZ);

    return A3D_OverlapBox(
        sizeX,
        sizeY,
        sizeZ,

        x,
        y,
        z + 0.1,

        0.0,
        0.0,
        angle,

        types,
        hitids,

        .flags = A3D_COLLIDE_ALL & ~A3D_COLLIDE_MAP
    ) == 0;
}
```

## Relacionadas

- [A3D_OverlapSphere](A3D_OverlapSphere-pt-BR): Acha tudo o que uma esfera sobrepõe.
- [A3D_OverlapModel](A3D_OverlapModel-pt-BR): Acha tudo o que um modelo sobreporia numa posição, como antes de colocar um objeto.
- [A3D_IsModelColliding](A3D_IsModelColliding-pt-BR): Se um modelo tocaria em algo numa posição.
