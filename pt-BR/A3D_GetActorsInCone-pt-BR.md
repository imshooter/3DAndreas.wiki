[English](A3D_GetActorsInCone) | [Español](A3D_GetActorsInCone-es) | **Português** | [Русский](A3D_GetActorsInCone-ru)

Acha os atores dentro de um cone, como a visão de um guarda, do mais perto para o mais longe.

Um ator é medido na altura do peito.

```pawn
native A3D_GetActorsInCone(
    Float:x,
    Float:y,
    Float:z,
    Float:directionX,
    Float:directionY,
    Float:directionZ,
    Float:angle,
    Float:range,
    actors[],
    size = sizeof (actors),
    worldid = -1,
    bool:sight = false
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
| `actors[]` | Os atores encontrados. |  |
| `size` | Espaço em `actors`. | `sizeof (actors)` |
| `worldid` | Mundo virtual dos atores, ou `-1` para qualquer um. | `-1` |
| `bool:sight` | Se o vértice precisa enxergar eles, com o mapa e os objetos estáticos no meio. | `false` |

## Retorno

- A quantidade de atores escritos.

## Observações

O cone funciona como na [A3D_GetPlayersInCone](A3D_GetPlayersInCone-pt-BR), medido no peito de cada ator.

## Exemplo

Diz se um jogador está na frente de um vendedor, do ponto de vista do jogador.

```pawn
stock bool:IsFacingShopkeeper(playerid, actorid) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:angle,
        actors[4],
        count
    ;

    GetPlayerPos(playerid, x, y, z);
    GetPlayerFacingAngle(playerid, angle);
    count = A3D_GetActorsInCone(
        x,
        y,
        z + 0.5,

        -floatsin(angle, degrees),
        floatcos(angle, degrees),
        0.0,
        30.0,
        4.0,
        actors,

        .worldid = GetPlayerVirtualWorld(playerid),
        .sight = true
    );

    for (new i; i != count; ++i) {
        if (actors[i] == actorid) {
            return true;
        }
    }

    return false;
}
```

## Relacionadas

- [A3D_GetActorsInSphere](A3D_GetActorsInSphere-pt-BR): Acha os atores a uma certa distância de um ponto, do mais perto para o mais longe.
- [A3D_GetPlayersInCone](A3D_GetPlayersInCone-pt-BR): Acha os jogadores dentro de um cone, como a visão de um guarda ou o espalhamento de uma escopeta, do mais perto para o mais longe.
