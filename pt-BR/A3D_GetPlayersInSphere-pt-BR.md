[English](A3D_GetPlayersInSphere) | [Español](A3D_GetPlayersInSphere-es) | **Português** | [Русский](A3D_GetPlayersInSphere-ru)

Acha os jogadores a uma certa distância de um ponto, do mais perto para o mais longe.

Jogadores que não deram spawn, estão mortos ou estão espectando ficam de fora.

```pawn
native A3D_GetPlayersInSphere(
    Float:x,
    Float:y,
    Float:z,
    Float:radius,
    players[],
    size = sizeof (players),
    worldid = -1,
    interiorid = -1,
    bool:sight = false
);
```

## Parâmetros

| Parâmetro | Descrição | Padrão |
| --- | --- | --- |
| `Float:x` | Centro no eixo X. |  |
| `Float:y` | Centro no eixo Y. |  |
| `Float:z` | Centro no eixo Z. |  |
| `Float:radius` | Distância do centro. |  |
| `players[]` | Os jogadores encontrados. |  |
| `size` | Espaço em `players`. | `sizeof (players)` |
| `worldid` | Mundo virtual dos jogadores, ou `-1` para qualquer um. | `-1` |
| `interiorid` | Interior dos jogadores, ou `-1` para qualquer um. | `-1` |
| `bool:sight` | Se o centro precisa enxergar eles, com o mapa e os objetos estáticos no meio. | `false` |

## Retorno

- A quantidade de jogadores escritos.

## Observações

Um jogador é medido a partir da posição dele, o centro do corpo, cerca de um metro acima dos pés. Jogadores que não deram spawn, estão mortos ou estão espectando ficam de fora. Jogadores em veículos também são encontrados, na própria posição.

Com `sight`, a linha do centro até o peito de cada jogador precisa estar livre do mapa e dos objetos estáticos, no mundo virtual pedido.

Os jogadores são escritos do mais perto para o mais longe, quantos couberem em `size`.

## Exemplo

Machuca os jogadores que uma explosão alcança, mas não os que estão atrás de uma parede.

```pawn
stock HurtAround(Float:x, Float:y, Float:z, Float:radius, worldid) {
    new
        players[MAX_PLAYERS],
        count = A3D_GetPlayersInSphere(x, y, z, radius, players, .worldid = worldid, .sight = true),
        Float:health
    ;

    for (new i; i != count; ++i) {
        GetPlayerHealth(players[i], health);
        SetPlayerHealth(players[i], health - 30.0);
    }
}
```

## Relacionadas

- [A3D_GetPlayersInCone](A3D_GetPlayersInCone-pt-BR): Acha os jogadores dentro de um cone, como a visão de um guarda ou o espalhamento de uma escopeta, do mais perto para o mais longe.
- [A3D_GetVehiclesInSphere](A3D_GetVehiclesInSphere-pt-BR): Acha os veículos a uma certa distância de um ponto, do mais perto para o mais longe.
- [A3D_GetActorsInSphere](A3D_GetActorsInSphere-pt-BR): Acha os atores a uma certa distância de um ponto, do mais perto para o mais longe.
- [A3D_OverlapSphere](A3D_OverlapSphere-pt-BR): Acha tudo o que uma esfera sobrepõe.
