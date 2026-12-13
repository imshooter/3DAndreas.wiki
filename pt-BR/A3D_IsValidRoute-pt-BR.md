[English](A3D_IsValidRoute) | [Español](A3D_IsValidRoute-es) | **Português** | [Русский](A3D_IsValidRoute-ru)

Se uma rota existe.

```pawn
native bool:A3D_IsValidRoute(Route:routeid);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `Route:routeid` | Rota a conferir. |

## Observações

Uma rota é válida desde o momento em que é encontrada até ser destruída, ou até o script que a encontrou ser descarregado. O id de uma rota destruída pode ir para a próxima rota, então só vale conferir um id enquanto o script ainda guarda ele.

## Exemplo

```pawn
stock bool:ShowIfValid(playerid, Route:routeid) {
    if (!A3D_IsValidRoute(routeid)) {
        return false;
    }

    return A3D_ShowRouteForPlayer(playerid, routeid);
}
```

## Relacionadas

- [A3D_FindRoute](A3D_FindRoute-pt-BR): Acha a melhor rota entre dois pontos pelos caminhos do jogo.
- [A3D_DestroyRoute](A3D_DestroyRoute-pt-BR): Destrói uma rota e esconde ela dos jogadores para quem ela aparece.
