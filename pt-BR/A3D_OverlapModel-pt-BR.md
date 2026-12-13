[English](A3D_OverlapModel) | [Español](A3D_OverlapModel-es) | **Português** | [Русский](A3D_OverlapModel-ru)

Acha tudo o que um modelo sobreporia numa posição, como antes de colocar um objeto.

O modelo conta como a forma com que ele se move: a que o `models.json` dá, ou a envoltória convexa da colisão, que cobre os vãos de um modelo oco.

```pawn
native A3D_OverlapModel(
    modelid,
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
| `modelid` | Modelo a colocar. |  |
| `Float:x` | Posição no eixo X. |  |
| `Float:y` | Posição no eixo Y. |  |
| `Float:z` | Posição no eixo Z. |  |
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
- `0` quando o modelo não tem colisão nem forma no `models.json`.

## Observações

O modelo conta como a envoltória convexa com que ele se move, que preenche os vãos. Uma cadeira conta como o bloco em volta das pernas, do assento e do encosto. A resposta é exata para modelos maciços e folgada para os ocos.

## Exemplo

Lista o que um móvel tocaria.

```pawn
stock ListObstacles(playerid, modelid, Float:x, Float:y, Float:z, Float:angle) {
    new
        A3D_HIT:types[8],
        hitids[8]
    ;

    new const
        count = A3D_OverlapModel(
            modelid,

            x,
            y,
            z,

            0.0,
            0.0,
            angle,

            types,
            hitids,

            .flags = A3D_COLLIDE_ALL & ~A3D_COLLIDE_MAP
        )
    ;

    for (new i; i != count; ++i) {
        SendClientMessage(playerid, -1, "In the way: type %i, id %i.", _:types[i], hitids[i]);
    }
}
```

## Relacionadas

- [A3D_IsModelColliding](A3D_IsModelColliding-pt-BR): Se um modelo tocaria em algo numa posição.
- [A3D_OverlapBox](A3D_OverlapBox-pt-BR): Acha tudo o que uma caixa sobrepõe, como o espaço que um veículo ou um objeto precisa.
- [A3D_CreateStaticObject](A3D_CreateStaticObject-pt-BR): Cria um objeto com física que nunca se move, com a forma da colisão de um modelo.
