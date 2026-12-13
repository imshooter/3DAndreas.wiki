[English](A3D_HideRouteForPlayer) | [Español](A3D_HideRouteForPlayer-es) | **Português** | [Русский](A3D_HideRouteForPlayer-ru)

Esconde a rota mostrada para um jogador.

```pawn
native bool:A3D_HideRouteForPlayer(playerid);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `playerid` | Jogador de quem esconder. |

## Retorno

- `true` quando a rota foi escondida.
- `false` quando nenhuma rota é mostrada para o jogador.

## Observações

A rota em si continua existindo e pode ser mostrada de novo. Destruir uma rota esconde ela de todos que a veem.

## Exemplo

```pawn
public OnPlayerCommandText(playerid, cmdtext[]) {
    if (strcmp(cmdtext, "/hideroute", true) == 0) {
        A3D_HideRouteForPlayer(playerid);

        return 1;
    }

    return 0;
}
```

## Relacionadas

- [A3D_ShowRouteForPlayer](A3D_ShowRouteForPlayer-pt-BR): Mostra uma rota no radar e no mapa de um jogador como uma linha que avança conforme ele anda.
- [A3D_DestroyRoute](A3D_DestroyRoute-pt-BR): Destrói uma rota e esconde ela dos jogadores para quem ela aparece.
