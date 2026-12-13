[English](A3D_GetPlayersOnScreen) | [Español](A3D_GetPlayersOnScreen-es) | **Português** | [Русский](A3D_GetPlayersOnScreen-ru)

Acha os jogadores na tela de um jogador, do mais perto para o mais longe, no mesmo mundo virtual e interior.

Um jogador é medido na altura do peito.

```pawn
native A3D_GetPlayersOnScreen(
    playerid,
    players[],
    size = sizeof (players),
    bool:sight = false,
    Float:range = 300.0
);
```

## Parâmetros

| Parâmetro | Descrição | Padrão |
| --- | --- | --- |
| `playerid` | Jogador dono da tela. |  |
| `players[]` | Os jogadores encontrados. |  |
| `size` | Espaço em `players`. | `sizeof (players)` |
| `bool:sight` | Se a câmera precisa enxergar eles, com o mapa e os objetos estáticos no meio. | `false` |
| `Float:range` | Até que distância da câmera procurar. | `300.0` |

## Retorno

- A quantidade de jogadores escritos.

## Observações

Um jogador aparece quando o peito dele está na tela, a menos de `range` da câmera, no mesmo mundo virtual e interior. Quem olha fica de fora, assim como os jogadores que não deram spawn, estão mortos ou estão espectando. Com `sight`, os jogadores escondidos pelo mapa ou por um objeto estático também ficam de fora. Os jogadores são escritos do mais perto para o mais longe da câmera.

## Exemplo

Mostra os inimigos que um jogador vê no radar só desse jogador.

```pawn
stock SpotEnemies(playerid) {
    new
        players[MAX_PLAYERS],
        count = A3D_GetPlayersOnScreen(playerid, players, .sight = true, .range = 150.0)
    ;

    for (new i; i != count; ++i) {
        if (GetPlayerTeam(players[i]) == GetPlayerTeam(playerid)) {
            continue;
        }

        SetPlayerMarkerForPlayer(playerid, players[i], 0xFF0000FF);
    }
}
```

## Relacionadas

- [A3D_GetVehiclesOnScreen](A3D_GetVehiclesOnScreen-pt-BR): Acha os veículos na tela de um jogador, do mais perto para o mais longe, no mesmo mundo virtual e interior, sem contar aquele em que ele está.
- [A3D_GetActorsOnScreen](A3D_GetActorsOnScreen-pt-BR): Acha os atores na tela de um jogador, do mais perto para o mais longe, no mesmo mundo virtual.
- [A3D_GetPlayersInCone](A3D_GetPlayersInCone-pt-BR): Acha os jogadores dentro de um cone, como a visão de um guarda ou o espalhamento de uma escopeta, do mais perto para o mais longe.
