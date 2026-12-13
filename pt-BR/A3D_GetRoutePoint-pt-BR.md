[English](A3D_GetRoutePoint) | [Español](A3D_GetRoutePoint-es) | **Português** | [Русский](A3D_GetRoutePoint-ru)

Lê um ponto de uma rota.

```pawn
native bool:A3D_GetRoutePoint(Route:routeid, index, &Float:x, &Float:y, &Float:z);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `Route:routeid` | Rota a ler. |
| `index` | Índice do ponto, a partir de `0`. |
| `&Float:x` | Ponto no eixo X. |
| `&Float:y` | Ponto no eixo Y. |
| `&Float:z` | Ponto no eixo Z. |

## Retorno

- `true` quando o ponto foi lido.
- `false` quando a rota ou o ponto não existem.

## Observações

O primeiro ponto é onde o início encontra os caminhos, e o último, onde o fim encontra. Numa caminhada na [malha de navegação](Navigation-Mesh-pt-BR), eles são o próprio início e o próprio fim, colocados no chão. A altura é a dos caminhos do jogo, perto do chão.

## Exemplo

Coloca um checkpoint de corrida num ponto de uma rota, apontando para o próximo.

```pawn
stock bool:ShowCheckpoint(playerid, Route:routeid, index) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:nextX,
        Float:nextY,
        Float:nextZ
    ;

    if (!A3D_GetRoutePoint(routeid, index, x, y, z)) {
        return false;
    }

    if (!A3D_GetRoutePoint(routeid, index + 1, nextX, nextY, nextZ)) {
        SetPlayerRaceCheckpoint(playerid, CP_TYPE_GROUND_FINISH, x, y, z, x, y, z, 8.0);

        return true;
    }

    SetPlayerRaceCheckpoint(playerid, CP_TYPE_GROUND_NORMAL, x, y, z, nextX, nextY, nextZ, 8.0);

    return true;
}
```

## Relacionadas

- [A3D_GetRoutePointCount](A3D_GetRoutePointCount-pt-BR): Quantidade de pontos de uma rota, do início ao fim.
- [A3D_GetRoutePoints](A3D_GetRoutePoints-pt-BR): Copia pontos de uma rota para três arrays.
- [A3D_GetRouteProgress](A3D_GetRouteProgress-pt-BR): Acha onde um ponto está ao longo de uma rota: a distância que falta, a distância até a rota e a próxima curva.
