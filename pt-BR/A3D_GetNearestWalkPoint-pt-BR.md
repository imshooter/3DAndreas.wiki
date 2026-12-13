[English](A3D_GetNearestWalkPoint) | [Español](A3D_GetNearestWalkPoint-es) | **Português** | [Русский](A3D_GetNearestWalkPoint-ru)

Acha o ponto mais próximo da malha de navegação, onde um pedestre pode ficar em pé.

```pawn
native bool:A3D_GetNearestWalkPoint(
    Float:x,
    Float:y,
    Float:z,
    &Float:walkX,
    &Float:walkY,
    &Float:walkZ,
    Float:reach = 3.0
);
```

## Parâmetros

| Parâmetro | Descrição | Padrão |
| --- | --- | --- |
| `Float:x` | Ponto no eixo X. |  |
| `Float:y` | Ponto no eixo Y. |  |
| `Float:z` | Ponto no eixo Z. |  |
| `&Float:walkX` | Ponto da malha no eixo X. |  |
| `&Float:walkY` | Ponto da malha no eixo Y. |  |
| `&Float:walkZ` | Ponto da malha no eixo Z. |  |
| `Float:reach` | Até que distância procurar na horizontal, em metros. Na vertical, procura o dobro. | `3.0` |

## Retorno

- `true` quando a malha está ao alcance.
- `false` quando não está ou não existe malha de navegação.

## Observações

O ponto fica num piso onde uma pessoa de 1,8 metro fica em pé, a pelo menos 35 centímetros de qualquer parede, então um ator ou um pickup colocado ali fica livre. `reach` procura essa distância na horizontal e o dobro para cima e para baixo, então um ponto dentro de uma parede ou no ar acima do piso acha o piso.

## Exemplo

Coloca um ator no chão perto de um ponto.

```pawn
stock CreateActorOnFloor(skin, Float:x, Float:y, Float:z, Float:angle) {
    new
        Float:walkX,
        Float:walkY,
        Float:walkZ
    ;

    if (!A3D_GetNearestWalkPoint(x, y, z, walkX, walkY, walkZ)) {
        return INVALID_ACTOR_ID;
    }

    return CreateActor(skin, walkX, walkY, walkZ + 1.0, angle);
}
```

## Relacionadas

- [A3D_GetRandomWalkPoint](A3D_GetRandomWalkPoint-pt-BR): Acha um ponto aleatório da malha de navegação dentro de um raio, até onde dá para andar a partir do centro, como o próximo lugar por onde um ator passeia.
- [A3D_WalkRayCast](A3D_WalkRayCast-pt-BR): Acha onde uma caminhada em linha reta entre dois pontos é barrada por uma parede, um prédio, uma beirada ou a água.
- [A3D_GetNearestPathPoint](A3D_GetNearestPathPoint-pt-BR): Acha o ponto mais próximo de um caminho que uma rota pode usar, e a direção do caminho nesse ponto.
