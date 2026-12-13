[English](A3D_GetRandomWalkPoint) | [Español](A3D_GetRandomWalkPoint-es) | **Português** | [Русский](A3D_GetRandomWalkPoint-ru)

Acha um ponto aleatório da malha de navegação dentro de um raio, até onde dá para andar a partir do centro, como o próximo lugar por onde um ator passeia.

```pawn
native bool:A3D_GetRandomWalkPoint(
    Float:x,
    Float:y,
    Float:z,
    Float:radius,
    &Float:walkX,
    &Float:walkY,
    &Float:walkZ
);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `Float:x` | Centro no eixo X. |
| `Float:y` | Centro no eixo Y. |
| `Float:z` | Centro no eixo Z. |
| `Float:radius` | Distância do centro, em metros. |
| `&Float:walkX` | Ponto encontrado no eixo X. |
| `&Float:walkY` | Ponto encontrado no eixo Y. |
| `&Float:walkZ` | Ponto encontrado no eixo Z. |

## Retorno

- `true` quando um ponto foi encontrado.
- `false` quando o centro está fora da malha ou não existe malha de navegação.

## Observações

Dá para chegar a pé no ponto a partir do centro, então ele nunca fica atrás de uma parede sem caminho em volta, num telhado ou num quintal fechado. Os pontos se espalham pela área por onde dá para andar dentro do raio.

## Exemplo

Solta um pickup num lugar aleatório até onde um jogador consegue andar.

```pawn
stock DropLoot(modelid, Float:x, Float:y, Float:z, Float:radius) {
    new
        Float:lootX,
        Float:lootY,
        Float:lootZ
    ;

    if (!A3D_GetRandomWalkPoint(x, y, z, radius, lootX, lootY, lootZ)) {
        return -1;
    }

    return CreatePickup(modelid, 1, lootX, lootY, lootZ + 0.5);
}
```

## Relacionadas

- [A3D_GetNearestWalkPoint](A3D_GetNearestWalkPoint-pt-BR): Acha o ponto mais próximo da malha de navegação, onde um pedestre pode ficar em pé.
- [A3D_FindRoute](A3D_FindRoute-pt-BR): Acha a melhor rota entre dois pontos pelos caminhos do jogo.
