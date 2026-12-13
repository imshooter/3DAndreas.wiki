[English](A3D_OnRouteLeft) | [Español](A3D_OnRouteLeft-es) | **Português** | [Русский](A3D_OnRouteLeft-ru)

Um jogador saiu da rota mostrada para ele.

Um jogador sai da rota quando fica 30 metros mais longe dela do que o mais perto que já esteve. Assim, uma rota mostrada para um jogador que está longe dela, como num estacionamento ao lado da estrada, espera ele se afastar. Ela não é chamada de novo até ele voltar a menos de 15 metros dessa distância.

```pawn
public A3D_OnRouteLeft(playerid, Route:routeid, Float:distance)
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `playerid` | Jogador que saiu da rota. |
| `Route:routeid` | Rota que ele deixou. |
| `Float:distance` | Distância do jogador até a rota. |

## Observações

O componente confere cinco vezes por segundo. A callback vem uma vez quando o jogador fica 30 metros mais longe da rota do que o mais perto que já esteve dela, e não vem de novo até ele voltar a menos de 15 metros dessa distância. Assim, uma rota mostrada para um jogador que está longe dela, como num estacionamento ao lado da estrada, espera ele se afastar em vez de chamar na hora. Uma rota nova a partir de onde o jogador está, como um GPS calcula, traz ele de volta. Ela é chamada no script que encontrou a rota.

## Exemplo

Acha o caminho de novo a partir de onde o jogador saiu.

```pawn
static
    Float:gDestination[MAX_PLAYERS][3]
;

public A3D_OnRouteLeft(playerid, Route:routeid, Float:distance) {
    new
        Float:x,
        Float:y,
        Float:z,
        Route:found
    ;

    GetPlayerPos(playerid, x, y, z);
    found = A3D_FindRoute(
        x,
        y,
        z,

        gDestination[playerid][0],
        gDestination[playerid][1],
        gDestination[playerid][2]
    );

    if (found == INVALID_ROUTE_ID) {
        return 1;
    }

    A3D_ShowRouteForPlayer(playerid, found);
    A3D_DestroyRoute(routeid);

    return 1;
}
```

## Relacionadas

- [A3D_ShowRouteForPlayer](A3D_ShowRouteForPlayer-pt-BR): Mostra uma rota no radar e no mapa de um jogador como uma linha que avança conforme ele anda.
- [A3D_OnRouteArrived](A3D_OnRouteArrived-pt-BR): Um jogador chegou ao fim da rota mostrada para ele. A rota continua no mapa até ser escondida ou destruída.
- [A3D_FindRoute](A3D_FindRoute-pt-BR): Acha a melhor rota entre dois pontos pelos caminhos do jogo.
