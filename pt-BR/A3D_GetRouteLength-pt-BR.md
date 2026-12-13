[English](A3D_GetRouteLength) | [Español](A3D_GetRouteLength-es) | **Português** | [Русский](A3D_GetRouteLength-ru)

Comprimento de uma rota, em metros.

```pawn
native Float:A3D_GetRouteLength(Route:routeid);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `Route:routeid` | Rota a medir. |

## Retorno

- O comprimento.
- `0.0` quando a rota não existe.

## Observações

O comprimento vai ao longo dos caminhos, de onde o início encontra eles até onde o fim encontra, com as caminhadas na [malha de navegação](Navigation-Mesh-pt-BR) nas duas pontas quando houver. Ele é medido em três dimensões, então uma subida conta.

## Exemplo

Calcula o preço de uma corrida de táxi pelo comprimento da estrada.

```pawn
stock TaxiFare(Route:routeid) {
    return 50 + floatround(A3D_GetRouteLength(routeid) / 100.0) * 5;
}
```

## Relacionadas

- [A3D_GetRouteTime](A3D_GetRouteTime-pt-BR): Tempo que uma rota leva, em segundos.
- [A3D_MeasureRoute](A3D_MeasureRoute-pt-BR): Mede a melhor rota entre dois pontos sem guardar ela, o que é mais rápido que encontrá-la.
- [A3D_GetRouteProgress](A3D_GetRouteProgress-pt-BR): Acha onde um ponto está ao longo de uma rota: a distância que falta, a distância até a rota e a próxima curva.
