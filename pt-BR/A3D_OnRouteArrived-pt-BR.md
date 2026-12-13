[English](A3D_OnRouteArrived) | [Español](A3D_OnRouteArrived-es) | **Português** | [Русский](A3D_OnRouteArrived-ru)

Um jogador chegou ao fim da rota mostrada para ele. A rota continua no mapa até ser escondida ou destruída.

```pawn
public A3D_OnRouteArrived(playerid, Route:routeid)
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `playerid` | Jogador que chegou. |
| `Route:routeid` | Rota que ele seguiu. |

## Observações

Um jogador chegou quando o fim da rota está a menos de 15 metros à frente dele ao longo da rota e ele está a menos de 30 metros da rota. A callback vem uma vez cada vez que a rota é mostrada, no script que a encontrou, e o valor de retorno não é usado. A rota continua no mapa até um script esconder ou destruir ela.

## Exemplo

```pawn
public A3D_OnRouteArrived(playerid, Route:routeid) {
    A3D_DestroyRoute(routeid);
    GameTextForPlayer(playerid, "~g~You arrived", 3000, 3);

    return 1;
}
```

## Relacionadas

- [A3D_ShowRouteForPlayer](A3D_ShowRouteForPlayer-pt-BR): Mostra uma rota no radar e no mapa de um jogador como uma linha que avança conforme ele anda.
- [A3D_OnRouteLeft](A3D_OnRouteLeft-pt-BR): Um jogador saiu da rota mostrada para ele.
- [A3D_GetRouteProgress](A3D_GetRouteProgress-pt-BR): Acha onde um ponto está ao longo de uma rota: a distância que falta, a distância até a rota e a próxima curva.
