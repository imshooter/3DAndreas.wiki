[English](A3D_GetPlayersInCone) | [Español](A3D_GetPlayersInCone-es) | **Português** | [Русский](A3D_GetPlayersInCone-ru)

Acha os jogadores dentro de um cone, como a visão de um guarda ou o espalhamento de uma escopeta, do mais perto para o mais longe.

Um jogador é medido na altura do peito. Com `sight`, um jogador atrás do mapa ou de um objeto estático fica de fora.

```pawn
native A3D_GetPlayersInCone(
    Float:x,
    Float:y,
    Float:z,
    Float:directionX,
    Float:directionY,
    Float:directionZ,
    Float:angle,
    Float:range,
    players[],
    size = sizeof (players),
    worldid = -1,
    interiorid = -1,
    bool:sight = false,
    exceptid = INVALID_PLAYER_ID
);
```

## Parâmetros

| Parâmetro | Descrição | Padrão |
| --- | --- | --- |
| `Float:x` | Vértice do cone no eixo X. |  |
| `Float:y` | Vértice no eixo Y. |  |
| `Float:z` | Vértice no eixo Z. |  |
| `Float:directionX` | Direção do cone no eixo X. |  |
| `Float:directionY` | Direção no eixo Y. |  |
| `Float:directionZ` | Direção no eixo Z. |  |
| `Float:angle` | Ângulo entre a direção e a lateral do cone, em graus. |  |
| `Float:range` | Comprimento do cone. |  |
| `players[]` | Os jogadores encontrados. |  |
| `size` | Espaço em `players`. | `sizeof (players)` |
| `worldid` | Mundo virtual dos jogadores, ou `-1` para qualquer um. | `-1` |
| `interiorid` | Interior dos jogadores, ou `-1` para qualquer um. | `-1` |
| `bool:sight` | Se o vértice precisa enxergar o jogador. | `false` |
| `exceptid` | Um jogador a deixar de fora, como quem está olhando. | `INVALID_PLAYER_ID` |

## Retorno

- A quantidade de jogadores escritos.

## Observações

O cone abre a partir do vértice ao longo da direção, que não precisa de um comprimento específico. `angle` é o ângulo entre essa direção e a lateral do cone, então `10.0` dá um cone de 20 graus de largura. Um jogador está dentro quando o peito dele fica dentro do cone e a menos de `range` do vértice.

Os jogadores são escritos do mais perto para o mais longe. `exceptid` deixa um jogador de fora, normalmente o que está no vértice.

## Exemplo

Acha quem um tiro de escopeta atinge, ao longo da câmera do atirador.

```pawn
stock GetShotgunTargets(playerid, targets[], size = sizeof (targets)) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:frontX,
        Float:frontY,
        Float:frontZ
    ;

    GetPlayerCameraPos(playerid, x, y, z);
    GetPlayerCameraFrontVector(playerid, frontX, frontY, frontZ);

    return A3D_GetPlayersInCone(
        x,
        y,
        z,

        frontX,
        frontY,
        frontZ,

        8.0,
        20.0,
        targets,
        size,
        GetPlayerVirtualWorld(playerid),
        GetPlayerInterior(playerid),
        true,
        playerid
    );
}
```

## Relacionadas

- [A3D_GetPlayersInSphere](A3D_GetPlayersInSphere-pt-BR): Acha os jogadores a uma certa distância de um ponto, do mais perto para o mais longe.
- [A3D_GetActorsInCone](A3D_GetActorsInCone-pt-BR): Acha os atores dentro de um cone, como a visão de um guarda, do mais perto para o mais longe.
- [A3D_IsLineOfSight](A3D_IsLineOfSight-pt-BR): Se não há nada entre dois pontos.
