[English](A3D_GetPlayerRoute) | [Español](A3D_GetPlayerRoute-es) | **Português** | [Русский](A3D_GetPlayerRoute-ru)

A rota mostrada para um jogador.

```pawn
native Route:A3D_GetPlayerRoute(playerid);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `playerid` | Jogador a conferir. |

## Retorno

- A rota.
- `INVALID_ROUTE_ID` quando nenhuma rota é mostrada para o jogador.

## Observações

A rota pode ser de outro script. Uma rota continua aparecendo depois que o jogador chega, até um script esconder ou destruir ela.

## Exemplo

```pawn
stock bool:IsFollowingRoute(playerid) {
    return A3D_GetPlayerRoute(playerid) != INVALID_ROUTE_ID;
}
```

## Relacionadas

- [A3D_ShowRouteForPlayer](A3D_ShowRouteForPlayer-pt-BR): Mostra uma rota no radar e no mapa de um jogador como uma linha que avança conforme ele anda.
- [A3D_HideRouteForPlayer](A3D_HideRouteForPlayer-pt-BR): Esconde a rota mostrada para um jogador.
