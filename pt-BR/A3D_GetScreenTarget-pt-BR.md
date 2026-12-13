[English](A3D_GetScreenTarget) | [Español](A3D_GetScreenTarget-es) | **Português** | [Русский](A3D_GetScreenTarget-ru)

Acha o que um ponto da tela de um jogador mostra, como o lugar onde ele clicou numa grade de text draws.

O jogador e o veículo em que ele está nunca são acertados.

```pawn
native bool:A3D_GetScreenTarget(
    playerid,
    Float:screenX,
    Float:screenY,
    &Float:x,
    &Float:y,
    &Float:z,
    &A3D_HIT:type = A3D_HIT_MAP,
    &hitid = 0,
    &material = 0,
    Float:range = 100.0,
    A3D_COLLIDE:flags = A3D_COLLIDE_ALL
);
```

## Parâmetros

| Parâmetro | Descrição | Padrão |
| --- | --- | --- |
| `playerid` | Jogador dono da tela. |  |
| `Float:screenX` | Ponto na horizontal da tela. |  |
| `Float:screenY` | Ponto na vertical da tela. |  |
| `&Float:x` | Ponto mostrado no eixo X. |  |
| `&Float:y` | Ponto mostrado no eixo Y. |  |
| `&Float:z` | Ponto mostrado no eixo Z. |  |
| `&A3D_HIT:type` | O que ele mostra. | `A3D_HIT_MAP` |
| `&hitid` | Modelo do objeto do mapa, ou o objeto com física, objeto estático, jogador, veículo ou ator. | `0` |
| `&material` | Superfície do jogo que ele mostra. | `0` |
| `Float:range` | Até que distância olhar. | `100.0` |
| `A3D_COLLIDE:flags` | O que pode ser mostrado. | `A3D_COLLIDE_ALL` |

## Retorno

- `true` quando algo aparece ali dentro de `range`.
- `false` quando nada aparece ou o jogador ainda não enviou uma câmera.

## Observações

O raio sai da câmera e passa pelo ponto da tela. O jogador e o veículo em que ele está nunca são acertados. O resto funciona como na [A3D_RayCast](A3D_RayCast-pt-BR).

Um text draw em que o jogador clica não dá posição nenhuma, só qual text draw foi. Uma grade de text draws clicáveis transforma cada clique num ponto da tela, e esta native transforma esse ponto num lugar do mundo.

## Exemplo

Um ataque aéreo no lugar em que um jogador clica, numa grade de seis células.

```pawn
static
    PlayerText:gCells[MAX_PLAYERS][6]
;

stock ShowStrikeGrid(playerid) {
    for (new i; i != 6; ++i) {
        gCells[playerid][i] = CreatePlayerTextDraw(
            playerid,
            106.7 + float(i % 3) * 213.3,
            112.0 + float(i / 3) * 224.0,
            "+"
        );
        PlayerTextDrawTextSize(playerid, gCells[playerid][i], 40.0, 40.0);
        PlayerTextDrawSetSelectable(playerid, gCells[playerid][i], true);
        PlayerTextDrawShow(playerid, gCells[playerid][i]);
    }

    SelectTextDraw(playerid, 0xFF0000FF);
}

public OnPlayerClickPlayerTextDraw(playerid, PlayerText:playertextid) {
    new
        Float:x,
        Float:y,
        Float:z,
        A3D_HIT:type,
        hitid,
        material
    ;

    for (new i; i != 6; ++i) {
        if (gCells[playerid][i] != playertextid) {
            continue;
        }

        if (A3D_GetScreenTarget(
            playerid,
            106.7 + float(i % 3) * 213.3,
            112.0 + float(i / 3) * 224.0,

            x,
            y,
            z,

            type,
            hitid,
            material,
            300.0
        )) {
            CreateExplosion(x, y, z, 7, 10.0);
        }

        return 1;
    }

    return 0;
}
```

## Relacionadas

- [A3D_ScreenToWorld](A3D_ScreenToWorld-pt-BR): Acha a direção para onde um ponto da tela de um jogador aponta, a partir da posição da câmera dele.
- [A3D_GetPlayerTarget](A3D_GetPlayerTarget-pt-BR): Acha para o que um jogador está olhando, pela câmera dele.
- [A3D_RayCast](A3D_RayCast-pt-BR): Acha a primeira coisa que um segmento entre dois pontos acerta.
