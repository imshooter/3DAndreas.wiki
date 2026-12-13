[English](A3D_IsPointInsideMap) | [Español](A3D_IsPointInsideMap-es) | **Português** | [Русский](A3D_IsPointInsideMap-ru)

Se um ponto está dentro da colisão do mapa, como um jogador que caiu embaixo do chão ou dentro de um modelo fechado.

A superfície acima do ponto precisa ser vista por trás, e nenhum piso abaixo dele pode ser visto por cima. Assim, um ponto embaixo de uma ponte, de um teto ou do piso de um interior colocado no céu está ao ar livre. Um ponto dentro de uma caixa ou de uma esfera do mapa está dentro.

```pawn
native bool:A3D_IsPointInsideMap(
    Float:x,
    Float:y,
    Float:z,
    &Float:depth = 0.0,
    worldid = -1,
    interiorid = -1
);
```

## Parâmetros

| Parâmetro | Descrição | Padrão |
| --- | --- | --- |
| `Float:x` | Ponto no eixo X. |  |
| `Float:y` | Ponto no eixo Y. |  |
| `Float:z` | Ponto no eixo Z. |  |
| `&Float:depth` | Quanto abaixo da superfície de cima o ponto está; `0.0` dentro de uma caixa ou de uma esfera. | `0.0` |
| `worldid` | Mundo virtual, pelos objetos do mapa removidos nele, ou `-1` para todos os mundos. | `-1` |
| `interiorid` | Interior a que se aplica, ou `-1` para todos os interiores. | `-1` |

## Retorno

- `true` quando o ponto está dentro do mapa.
- `false` quando está ao ar livre.

## Como funciona

A colisão do jogo é uma casca de faces sem nada dentro, e cada face é sólida de um lado só. A native olha para cima e para baixo a partir do ponto:

1. Um ponto dentro de uma caixa ou de uma esfera do mapa está dentro, com `depth` igual a `0.0`.
2. Se não, um raio sobe. A primeira face que ele encontra precisa ser vista por trás, ou seja, de dentro do modelo. Uma face vista de frente, ou nenhuma face, deixa o ponto ao ar livre.
3. Depois, um raio desce. Quando a primeira face embaixo é vista de frente, ela é um piso embaixo do ponto e o ponto está ao ar livre. É isso que deixa fora do mapa um ponto embaixo de uma ponte, de um teto ou de um interior colocado no céu.

`depth` é a distância do ponto até a face de cima. Os objetos do mapa removidos em `worldid` com a [A3D_RemoveBuilding](A3D_RemoveBuilding-pt-BR) ficam de fora. Só o mapa conta, não os objetos com física nem os estáticos.

## Limites

Um ponto dentro de um modelo sem face de baixo, como uma pedra apoiada no terreno, enxerga o terreno de baixo por cima e conta como ao ar livre. Um ponto embaixo do terreno ou dentro de um modelo fechado é detectado. Em toda Los Santos, cada ponto a um metro acima do chão ficou ao ar livre, e 354 de 400 pontos a três metros abaixo dele ficaram dentro.

## Exemplo

Traz de volta para o mapa, a cada poucos segundos, os jogadores que caíram embaixo dele.

```pawn
forward @Rescue_Check();
public @Rescue_Check() {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:depth,
        Float:groundZ
    ;

    for (new playerid; playerid != MAX_PLAYERS; ++playerid) {
        if (GetPlayerState(playerid) != PLAYER_STATE_ONFOOT) {
            continue;
        }

        GetPlayerPos(playerid, x, y, z);

        if (!A3D_IsPointInsideMap(x, y, z, depth, GetPlayerVirtualWorld(playerid))) {
            continue;
        }

        if (A3D_FindGround(x, y, z + depth + 2.0, groundZ, GetPlayerVirtualWorld(playerid))) {
            SetPlayerPos(playerid, x, y, groundZ + 1.0);
        }
    }

    return 1;
}

public OnGameModeInit() {
    SetTimer("@Rescue_Check", 3000, true);

    return 1;
}
```

## Relacionadas

- [A3D_FindGround](A3D_FindGround-pt-BR): Acha o chão embaixo de um ponto.
- [A3D_FindRandomPoint](A3D_FindRandomPoint-pt-BR): Acha um lugar aleatório no chão em volta de um ponto onde algo cabe, como um spawn ou um item largado.
- [A3D_RemoveBuilding](A3D_RemoveBuilding-pt-BR): Remove os objetos do mapa de um modelo em volta de um ponto, como o `RemoveBuildingForPlayer` faz com o que os jogadores veem.
