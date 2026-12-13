[English](A3D_GetRoutePointCount) | [Español](A3D_GetRoutePointCount-es) | **Português** | [Русский](A3D_GetRoutePointCount-ru)

Quantidade de pontos de uma rota, do início ao fim.

```pawn
native A3D_GetRoutePointCount(Route:routeid);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `Route:routeid` | Rota a ler. |

## Retorno

- A quantidade de pontos.
- `0` quando a rota não existe.

## Observações

Uma rota tem um ponto em cada nó dos caminhos que ela segue, e um onde começa e outro onde termina. Nas estradas, os nós ficam a uns quinze metros um do outro, mais perto nas curvas, então uma rota de um lado a outro do mapa tem algumas centenas de pontos.

## Exemplo

```pawn
stock PrintRoute(Route:routeid) {
    new
        Float:x,
        Float:y,
        Float:z
    ;

    for (new index, count = A3D_GetRoutePointCount(routeid); index != count; ++index) {
        A3D_GetRoutePoint(routeid, index, x, y, z);
        printf("%i: %.1f %.1f %.1f", index, x, y, z);
    }
}
```

## Relacionadas

- [A3D_GetRoutePoint](A3D_GetRoutePoint-pt-BR): Lê um ponto de uma rota.
- [A3D_GetRoutePoints](A3D_GetRoutePoints-pt-BR): Copia pontos de uma rota para três arrays.
