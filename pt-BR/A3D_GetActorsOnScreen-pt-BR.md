[English](A3D_GetActorsOnScreen) | [Español](A3D_GetActorsOnScreen-es) | **Português** | [Русский](A3D_GetActorsOnScreen-ru)

Acha os atores na tela de um jogador, do mais perto para o mais longe, no mesmo mundo virtual.

```pawn
native A3D_GetActorsOnScreen(
    playerid,
    actors[],
    size = sizeof (actors),
    bool:sight = false,
    Float:range = 300.0
);
```

## Parâmetros

| Parâmetro | Descrição | Padrão |
| --- | --- | --- |
| `playerid` | Jogador dono da tela. |  |
| `actors[]` | Os atores encontrados. |  |
| `size` | Espaço em `actors`. | `sizeof (actors)` |
| `bool:sight` | Se a câmera precisa enxergar eles, com o mapa e os objetos estáticos no meio. | `false` |
| `Float:range` | Até que distância da câmera procurar. | `300.0` |

## Retorno

- A quantidade de atores escritos.

## Observações

Um ator aparece quando o peito dele está na tela, a menos de `range` da câmera, no mesmo mundo virtual. Atores não têm interior. Com `sight`, os atores escondidos pelo mapa ou por um objeto estático também ficam de fora.

## Exemplo

Os atores para quem o jogador olha se viram para ele.

```pawn
stock FaceViewer(playerid) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:actorX,
        Float:actorY,
        Float:actorZ,
        actors[8],
        count = A3D_GetActorsOnScreen(playerid, actors, .sight = true, .range = 20.0)
    ;

    GetPlayerPos(playerid, x, y, z);

    for (new i; i != count; ++i) {
        GetActorPos(actors[i], actorX, actorY, actorZ);
        SetActorFacingAngle(actors[i], atan2(actorX - x, y - actorY));
    }
}
```

## Relacionadas

- [A3D_GetPlayersOnScreen](A3D_GetPlayersOnScreen-pt-BR): Acha os jogadores na tela de um jogador, do mais perto para o mais longe, no mesmo mundo virtual e interior.
- [A3D_GetActorsInCone](A3D_GetActorsInCone-pt-BR): Acha os atores dentro de um cone, como a visão de um guarda, do mais perto para o mais longe.
