[English](A3D_GetRouteTime) | [Español](A3D_GetRouteTime-es) | **Português** | [Русский](A3D_GetRouteTime-ru)

Tempo que uma rota leva, em segundos.

Os veículos andam a 36 metros por segundo nas rodovias, a 22 nas outras estradas e a 14 nas estradas sem trânsito, e perdem o tempo que as curvas custam. Os barcos navegam a 15 metros por segundo e os pedestres correm a 5.

```pawn
native Float:A3D_GetRouteTime(Route:routeid);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `Route:routeid` | Rota a medir. |

## Retorno

- O tempo.
- `0.0` quando a rota não existe.

## Observações

O tempo é uma estimativa para um motorista que segue as velocidades de [Tipos de rota](Route-Types-pt-BR) e perde o tempo que cada curva custa: dois segundos para a direita, cinco para a esquerda e trinta para o retorno. Os jogadores dirigem mais rápido que isso numa cidade vazia e mais devagar numa cheia, então o tempo serve mais para comparar rotas e dar uma ideia da espera do que como promessa.

## Exemplo

```pawn
stock bool:InTimeFor(Route:routeid, seconds) {
    return A3D_GetRouteTime(routeid) <= float(seconds);
}
```

## Relacionadas

- [A3D_GetRouteLength](A3D_GetRouteLength-pt-BR): Comprimento de uma rota, em metros.
- [A3D_MeasureRoute](A3D_MeasureRoute-pt-BR): Mede a melhor rota entre dois pontos sem guardar ela, o que é mais rápido que encontrá-la.
