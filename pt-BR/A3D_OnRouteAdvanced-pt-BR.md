[English](A3D_OnRouteAdvanced) | [Español](A3D_OnRouteAdvanced-es) | **Português** | [Русский](A3D_OnRouteAdvanced-ru)

Um jogador avançou na rota mostrada para ele: a próxima curva ou a distância até ela mudou.

Vem no máximo cinco vezes por segundo, quando a próxima curva muda ou a distância até ela passa por um múltiplo de dez metros, e não vem enquanto o jogador está longe da rota. Serve para um texto que mostra a próxima curva sem timer.

```pawn
public A3D_OnRouteAdvanced(
    playerid,
    Route:routeid,
    Float:remaining,
    A3D_TURN:turn,
    Float:turnDistance
)
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `playerid` | Jogador que vê a rota. |
| `Route:routeid` | Rota que ele segue. |
| `Float:remaining` | Distância que falta até o fim da rota, em metros. |
| `A3D_TURN:turn` | A próxima curva, ou `A3D_TURN_NONE` quando o próximo é o fim. |
| `Float:turnDistance` | Distância até a próxima curva, ou até o fim quando não sobra nenhuma. |

## Observações

O componente confere cinco vezes por segundo e chama a callback quando a próxima curva muda ou a distância até ela passa por um múltiplo de dez metros, então um texto com a próxima curva não precisa de timer. A primeira chamada vem na primeira conferência depois que a rota é mostrada, e nenhuma vem enquanto o jogador está longe da rota. Ela é chamada no script que encontrou a rota, e o valor de retorno não é usado.

## Exemplo

Escreve a próxima curva num text draw do jogador.

```pawn
static
    PlayerText:gTurnText[MAX_PLAYERS]
;

static const gTurnName[A3D_TURN][] = {
    "Arrive",
    "Keep left",
    "Turn left",
    "Sharp left",
    "Keep right",
    "Turn right",
    "Sharp right",
    "Turn back"
};

public A3D_OnRouteAdvanced(playerid, Route:routeid, Float:remaining, A3D_TURN:turn, Float:turnDistance) {
    PlayerTextDrawSetString(
        playerid,
        gTurnText[playerid],
        "%s in %i m~n~%.1f km to go",
        gTurnName[turn],
        floatround(turnDistance),
        remaining / 1000.0
    );

    return 1;
}
```

## Relacionadas

- [A3D_ShowRouteForPlayer](A3D_ShowRouteForPlayer-pt-BR): Mostra uma rota no radar e no mapa de um jogador como uma linha que avança conforme ele anda.
- [A3D_GetRouteProgress](A3D_GetRouteProgress-pt-BR): Acha onde um ponto está ao longo de uma rota: a distância que falta, a distância até a rota e a próxima curva.
- [A3D_OnRouteLeft](A3D_OnRouteLeft-pt-BR): Um jogador saiu da rota mostrada para ele.
