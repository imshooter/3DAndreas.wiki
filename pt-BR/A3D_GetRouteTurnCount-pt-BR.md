[English](A3D_GetRouteTurnCount) | [Español](A3D_GetRouteTurnCount-es) | **Português** | [Русский](A3D_GetRouteTurnCount-ru)

Quantidade de curvas de uma rota.

```pawn
native A3D_GetRouteTurnCount(Route:routeid);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `Route:routeid` | Rota a ler. |

## Retorno

- A quantidade de curvas.
- `0` quando a rota não existe.

## Observações

Só contam as curvas nos cruzamentos, onde um motorista escolhe um caminho. Uma estrada que faz curva entre cruzamentos não dá nenhuma. Uma rota de alguns quilômetros tem umas dez.

## Exemplo

```pawn
stock PrintTurns(Route:routeid) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:distance,
        A3D_TURN:turn
    ;

    for (new index, count = A3D_GetRouteTurnCount(routeid); index != count; ++index) {
        turn = A3D_GetRouteTurn(routeid, index, x, y, z, distance);
        printf("after %.0f metres, turn %i", distance, _:turn);
    }
}
```

## Relacionadas

- [A3D_GetRouteTurn](A3D_GetRouteTurn-pt-BR): Lê uma curva de uma rota, num cruzamento onde mais de dois caminhos se encontram.
- [A3D_GetRouteProgress](A3D_GetRouteProgress-pt-BR): Acha onde um ponto está ao longo de uma rota: a distância que falta, a distância até a rota e a próxima curva.
