[English](A3D_WorldToScreen) | [Español](A3D_WorldToScreen-es) | **Português** | [Русский](A3D_WorldToScreen-ru)

Acha onde um ponto do mundo aparece na tela de um jogador.

Um ponto ao lado da tela ganha coordenadas fora dela.

```pawn
native bool:A3D_WorldToScreen(playerid, Float:x, Float:y, Float:z, &Float:screenX, &Float:screenY);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `playerid` | Jogador dono da tela. |
| `Float:x` | Ponto no eixo X. |
| `Float:y` | Ponto no eixo Y. |
| `Float:z` | Ponto no eixo Z. |
| `&Float:screenX` | Onde ele aparece na horizontal da tela. |
| `&Float:screenY` | Onde ele aparece na vertical da tela. |

## Retorno

- `true` quando o ponto fica na frente da câmera.
- `false` quando fica atrás dela ou o jogador ainda não enviou uma câmera.

## Observações

As coordenadas são as dos text draws: 640 unidades de largura e 448 de altura, a partir do canto superior esquerdo, seja qual for a resolução do jogador. [A tela](Screen-pt-BR) explica como elas são calculadas a partir da câmera que o cliente envia.

Um ponto ao lado ou acima da tela ganha coordenadas fora dela, o que permite que uma seta na borda aponte para ele. Um ponto atrás da câmera não ganha nenhuma e a native retorna `false`. Nada é conferido no meio do caminho, então o ponto pode estar escondido por uma parede. A [A3D_IsPointOnScreen](A3D_IsPointOnScreen-pt-BR) pode conferir isso.

## Exemplo

Mantém uma marca em cima de um veículo na tela de um jogador.

```pawn
static
    PlayerText:gMark[MAX_PLAYERS] = { INVALID_PLAYER_TEXT_DRAW, ... }
;

forward @Mark_Update(playerid, vehicleid);
public @Mark_Update(playerid, vehicleid) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:screenX,
        Float:screenY
    ;

    GetVehiclePos(vehicleid, x, y, z);

    if (!A3D_WorldToScreen(playerid, x, y, z + 1.5, screenX, screenY)) {
        PlayerTextDrawHide(playerid, gMark[playerid]);

        return 1;
    }

    PlayerTextDrawSetPos(playerid, gMark[playerid], screenX, screenY);
    PlayerTextDrawShow(playerid, gMark[playerid]);

    return 1;
}

stock MarkVehicle(playerid, vehicleid) {
    gMark[playerid] = CreatePlayerTextDraw(playerid, 0.0, 0.0, "V");
    SetTimerEx("@Mark_Update", 100, true, "ii", playerid, vehicleid);
}
```

## Relacionadas

- [A3D_ScreenToWorld](A3D_ScreenToWorld-pt-BR): Acha a direção para onde um ponto da tela de um jogador aponta, a partir da posição da câmera dele.
- [A3D_IsPointOnScreen](A3D_IsPointOnScreen-pt-BR): Se um ponto aparece na tela de um jogador.
- [A3D_GetPlayersOnScreen](A3D_GetPlayersOnScreen-pt-BR): Acha os jogadores na tela de um jogador, do mais perto para o mais longe, no mesmo mundo virtual e interior.
