[English](A3D_GetRouteProgress) | [Español](A3D_GetRouteProgress-es) | **Português** | [Русский](A3D_GetRouteProgress-ru)

Acha onde um ponto está ao longo de uma rota: a distância que falta, a distância até a rota e a próxima curva.

O ponto vai para a parte mais próxima da rota e, onde a rota passa duas vezes pelo mesmo lugar, para a parte mais perto de onde a última chamada o colocou. Uma distância até a rota que não para de crescer quer dizer que o jogador pegou outro caminho, e uma rota nova a partir de onde ele está traz ele de volta.

```pawn
native bool:A3D_GetRouteProgress(
    Route:routeid,
    Float:x,
    Float:y,
    Float:z,
    &Float:remaining,
    &Float:away = 0.0,
    &next = 0,
    &A3D_TURN:turn = A3D_TURN_NONE,
    &Float:turnDistance = 0.0
);
```

## Parâmetros

| Parâmetro | Descrição | Padrão |
| --- | --- | --- |
| `Route:routeid` | Rota a seguir. |  |
| `Float:x` | Ponto no eixo X. |  |
| `Float:y` | Ponto no eixo Y. |  |
| `Float:z` | Ponto no eixo Z. |  |
| `&Float:remaining` | Distância que falta até o fim da rota, em metros. |  |
| `&Float:away` | Distância do ponto até a rota. | `0.0` |
| `&next` | Índice do próximo ponto da rota. | `0` |
| `&A3D_TURN:turn` | A próxima curva, ou `A3D_TURN_NONE` quando não sobra nenhuma. | `A3D_TURN_NONE` |
| `&Float:turnDistance` | Distância até a próxima curva, ou até o fim quando não sobra nenhuma. | `0.0` |

## Retorno

- `true` quando a rota existe.
- `false` quando não existe.

## Observações

É o que um GPS pergunta mais ou menos a cada segundo. `remaining` e a próxima curva dão o que o jogador lê, e um `away` crescendo diz que ele pegou outro caminho. A [A3D_ShowRouteForPlayer](A3D_ShowRouteForPlayer-pt-BR) faz o mesmo sozinha com a rota que mostra, e chama a [A3D_OnRouteLeft](A3D_OnRouteLeft-pt-BR) e a [A3D_OnRouteArrived](A3D_OnRouteArrived-pt-BR).

A busca começa em volta da parte da rota que a última chamada achou, então custa alguns microssegundos seja qual for o comprimento da rota.

## Exemplo

Escreve a próxima curva num text draw do jogador.

```pawn
stock UpdateDirections(playerid, Route:routeid, PlayerText:text) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:remaining,
        Float:away,
        next,
        A3D_TURN:turn,
        Float:turnDistance
    ;

    GetPlayerPos(playerid, x, y, z);
    A3D_GetRouteProgress(routeid, x, y, z, remaining, away, next, turn, turnDistance);

    if (turn == A3D_TURN_NONE) {
        PlayerTextDrawSetString(playerid, text, "Arrive in %i m", floatround(remaining));

        return;
    }

    PlayerTextDrawSetString(
        playerid,
        text,
        "Turn in %i m, %.1f km to go",
        floatround(turnDistance),
        remaining / 1000.0
    );
}
```

## Relacionadas

- [A3D_GetRouteTurn](A3D_GetRouteTurn-pt-BR): Lê uma curva de uma rota, num cruzamento onde mais de dois caminhos se encontram.
- [A3D_ShowRouteForPlayer](A3D_ShowRouteForPlayer-pt-BR): Mostra uma rota no radar e no mapa de um jogador como uma linha que avança conforme ele anda.
- [A3D_OnRouteLeft](A3D_OnRouteLeft-pt-BR): Um jogador saiu da rota mostrada para ele.
- [A3D_OnRouteArrived](A3D_OnRouteArrived-pt-BR): Um jogador chegou ao fim da rota mostrada para ele. A rota continua no mapa até ser escondida ou destruída.
