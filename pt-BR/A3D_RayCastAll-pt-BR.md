[English](A3D_RayCastAll) | [Español](A3D_RayCastAll-es) | **Português** | [Русский](A3D_RayCastAll-ru)

Acha tudo o que um segmento acerta, do mais perto para o mais longe.

Um modelo que o segmento atravessa é acertado onde ele entra e onde ele sai.

```pawn
native A3D_RayCastAll(
    Float:startX,
    Float:startY,
    Float:startZ,
    Float:endX,
    Float:endY,
    Float:endZ,
    Float:x[],
    Float:y[],
    Float:z[],
    A3D_HIT:types[],
    hitids[],
    materials[],
    size = sizeof (x),
    worldid = -1,
    A3D_COLLIDE:flags = A3D_COLLIDE_ALL,
    interiorid = -1
);
```

## Parâmetros

| Parâmetro | Descrição | Padrão |
| --- | --- | --- |
| `Float:startX` | Início do segmento no eixo X. |  |
| `Float:startY` | Início no eixo Y. |  |
| `Float:startZ` | Início no eixo Z. |  |
| `Float:endX` | Fim do segmento no eixo X. |  |
| `Float:endY` | Fim no eixo Y. |  |
| `Float:endZ` | Fim no eixo Z. |  |
| `Float:x[]` | Pontos acertados no eixo X. |  |
| `Float:y[]` | Pontos acertados no eixo Y. |  |
| `Float:z[]` | Pontos acertados no eixo Z. |  |
| `A3D_HIT:types[]` | O que cada ponto acertou. |  |
| `hitids[]` | Qual coisa cada ponto acertou, como o `hitid` da `A3D_RayCast`. |  |
| `materials[]` | Superfície do jogo em cada ponto. |  |
| `size` | Espaço em cada array. | `sizeof (x)` |
| `worldid` | Mundo virtual onde procurar, ou `-1` para todos os mundos. | `-1` |
| `A3D_COLLIDE:flags` | O que o segmento pode acertar. | `A3D_COLLIDE_ALL` |
| `interiorid` | Interior a que se aplica, ou `-1` para todos os interiores. | `-1` |

## Retorno

- A quantidade de pontos escritos.

## Observações

Todos os acertos ao longo do segmento são escritos, do mais perto para o mais longe, até os arrays encherem. Um modelo que o segmento atravessa dá dois acertos, um onde ele entra e outro onde sai. Com `A3D_COLLIDE_WATER`, o lugar onde o segmento cruza a água é um dos acertos.

O valor de retorno conta os acertos escritos, então um array cheio pode querer dizer que outros acertos ficaram de fora. Os seis arrays precisam ter `size` células cada.

## Exemplo

Conta as paredes do mapa entre dois pontos, como um tiro que atravessa elas faria.

```pawn
stock CountWalls(Float:x1, Float:y1, Float:z1, Float:x2, Float:y2, Float:z2) {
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
            materials,

            .flags = A3D_COLLIDE_MAP
        )
    ;

    return (count + 1) / 2;
}
```

## Relacionadas

- [A3D_RayCast](A3D_RayCast-pt-BR): Acha a primeira coisa que um segmento entre dois pontos acerta.
- [A3D_OverlapSphere](A3D_OverlapSphere-pt-BR): Acha tudo o que uma esfera sobrepõe.
