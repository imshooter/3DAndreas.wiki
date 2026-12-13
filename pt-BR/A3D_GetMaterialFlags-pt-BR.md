[English](A3D_GetMaterialFlags) | [Español](A3D_GetMaterialFlags-es) | **Português** | [Русский](A3D_GetMaterialFlags-ru)

Acha o que o jogo diz de uma superfície, como se as balas atravessam ela ou se ela é areia, vidro ou escada.

```pawn
native A3D_MATERIAL:A3D_GetMaterialFlags(material);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `material` | Superfície a ler. |

## Retorno

- Os flags da superfície.
- `A3D_MATERIAL:0` quando essa superfície não existe ou o banco de dados não tem superfícies.

## Observações

Cada flag é uma coluna do `surfinfo.dat` que não é zero para a superfície. [Superfícies](Surfaces-pt-BR) lista os flags de cada superfície. Os que os scripts mais usam:

| Flag | Significado |
| --- | --- |
| `A3D_MATERIAL_SHOOT_THROUGH` | As balas atravessam, como numa cerca de arame. |
| `A3D_MATERIAL_SEE_THROUGH` | A visão atravessa, como numa cerca ou num vidro. |
| `A3D_MATERIAL_GLASS` | A superfície é vidro. |
| `A3D_MATERIAL_STAIRS` | A superfície é um degrau de escada. |
| `A3D_MATERIAL_SAND` | A superfície é areia. |
| `A3D_MATERIAL_WATER` | A superfície é água, como uma fonte. |
| `A3D_MATERIAL_NO_SPRINT` | Os jogadores não conseguem correr rápido nela. |
| `A3D_MATERIAL_CLIMBABLE` | Os jogadores podem escalar. |

## Exemplo

Um tiro que atravessa cercas de arame e para na primeira parede.

```pawn
stock bool:GetShotEnd(
    Float:x1,
    Float:y1,
    Float:z1,
    Float:x2,
    Float:y2,
    Float:z2,
    &Float:endX,
    &Float:endY,
    &Float:endZ
) {
    new
        Float:x[16],
        Float:y[16],
        Float:z[16],
        A3D_HIT:types[16],
        hitids[16],
        materials[16]
    ;

    new const
        count = A3D_RayCastAll(
            x1,
            y1,
            z1,

            x2,
            y2,
            z2,

            x,
            y,
            z,

            types,
            hitids,
            materials
        )
    ;

    for (new i; i != count; ++i) {
        if ((A3D_GetMaterialFlags(materials[i]) & A3D_MATERIAL_SHOOT_THROUGH) != A3D_MATERIAL:0) {
            continue;
        }

        endX = x[i];
        endY = y[i];
        endZ = z[i];

        return true;
    }

    return false;
}
```

## Relacionadas

- [A3D_GetMaterialName](A3D_GetMaterialName-pt-BR): Acha o nome que o jogo dá a uma superfície, como `TARMAC` ou `GRASS_SHORT_LUSH`.
- [A3D_RayCastAll](A3D_RayCastAll-pt-BR): Acha tudo o que um segmento acerta, do mais perto para o mais longe.
