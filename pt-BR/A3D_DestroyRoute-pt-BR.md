[English](A3D_DestroyRoute) | [Español](A3D_DestroyRoute-es) | **Português** | [Русский](A3D_DestroyRoute-ru)

Destrói uma rota e esconde ela dos jogadores para quem ela aparece.

```pawn
native bool:A3D_DestroyRoute(Route:routeid);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `Route:routeid` | Rota a destruir. |

## Retorno

- `true` quando a rota foi destruída.
- `false` quando a rota não existe.

## Observações

Os jogadores que viam a rota deixam de ver, e o id dela pode ir para a próxima rota encontrada. Um script que guarda os ids das rotas deve colocá-los de volta em `INVALID_ROUTE_ID` quando destruir as rotas. As rotas de um script são destruídas quando ele é descarregado.

## Exemplo

Esquece a rota de um jogador que sai do servidor.

```pawn
static
    Route:gDelivery[MAX_PLAYERS] = { INVALID_ROUTE_ID, ... }
;

public OnPlayerDisconnect(playerid, reason) {
    A3D_DestroyRoute(gDelivery[playerid]);
    gDelivery[playerid] = INVALID_ROUTE_ID;

    return 1;
}
```

## Relacionadas

- [A3D_FindRoute](A3D_FindRoute-pt-BR): Acha a melhor rota entre dois pontos pelos caminhos do jogo.
- [A3D_IsValidRoute](A3D_IsValidRoute-pt-BR): Se uma rota existe.
- [A3D_HideRouteForPlayer](A3D_HideRouteForPlayer-pt-BR): Esconde a rota mostrada para um jogador.
