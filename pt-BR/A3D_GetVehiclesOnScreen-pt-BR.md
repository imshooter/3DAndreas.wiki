[English](A3D_GetVehiclesOnScreen) | [Español](A3D_GetVehiclesOnScreen-es) | **Português** | [Русский](A3D_GetVehiclesOnScreen-ru)

Acha os veículos na tela de um jogador, do mais perto para o mais longe, no mesmo mundo virtual e interior, sem contar aquele em que ele está.

```pawn
native A3D_GetVehiclesOnScreen(
    playerid,
    vehicles[],
    size = sizeof (vehicles),
    bool:sight = false,
    Float:range = 300.0
);
```

## Parâmetros

| Parâmetro | Descrição | Padrão |
| --- | --- | --- |
| `playerid` | Jogador dono da tela. |  |
| `vehicles[]` | Os veículos encontrados. |  |
| `size` | Espaço em `vehicles`. | `sizeof (vehicles)` |
| `bool:sight` | Se a câmera precisa enxergar eles, com o mapa e os objetos estáticos no meio. | `false` |
| `Float:range` | Até que distância da câmera procurar. | `300.0` |

## Retorno

- A quantidade de veículos escritos.

## Observações

Um veículo aparece quando o centro dele está na tela, a menos de `range` da câmera, no mesmo mundo virtual e interior. O veículo em que está quem olha fica de fora. Com `sight`, os veículos escondidos pelo mapa ou por um objeto estático também ficam de fora.

## Exemplo

```pawn
stock CountVehiclesInView(playerid) {
    new
        vehicles[64]
    ;

    return A3D_GetVehiclesOnScreen(playerid, vehicles, .sight = true, .range = 100.0);
}
```

## Relacionadas

- [A3D_GetPlayersOnScreen](A3D_GetPlayersOnScreen-pt-BR): Acha os jogadores na tela de um jogador, do mais perto para o mais longe, no mesmo mundo virtual e interior.
- [A3D_GetActorsOnScreen](A3D_GetActorsOnScreen-pt-BR): Acha os atores na tela de um jogador, do mais perto para o mais longe, no mesmo mundo virtual.
- [A3D_GetVehiclesInSphere](A3D_GetVehiclesInSphere-pt-BR): Acha os veículos a uma certa distância de um ponto, do mais perto para o mais longe.
