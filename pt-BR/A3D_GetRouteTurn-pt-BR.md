[English](A3D_GetRouteTurn) | [Español](A3D_GetRouteTurn-es) | **Português** | [Русский](A3D_GetRouteTurn-ru)

Lê uma curva de uma rota, num cruzamento onde mais de dois caminhos se encontram.

Curvas a poucos metros uma da outra contam como uma, então atravessar uma avenida com canteiro é uma curva só. Uma rota que começa contra o `heading` começa com `A3D_TURN_BACK` no primeiro ponto.

```pawn
native A3D_TURN:A3D_GetRouteTurn(
    Route:routeid,
    index,
    &Float:x,
    &Float:y,
    &Float:z,
    &Float:distance = 0.0
);
```

## Parâmetros

| Parâmetro | Descrição | Padrão |
| --- | --- | --- |
| `Route:routeid` | Rota a ler. |  |
| `index` | Índice da curva, a partir de `0`. |  |
| `&Float:x` | Cruzamento no eixo X. |  |
| `&Float:y` | Cruzamento no eixo Y. |  |
| `&Float:z` | Cruzamento no eixo Z. |  |
| `&Float:distance` | Distância do início da rota até o cruzamento, em metros. | `0.0` |

## Retorno

- A curva.
- `A3D_TURN_NONE` quando a rota ou a curva não existem.

## Observações

O ângulo de uma curva é medido entre as direções das estradas alguns metros antes e depois do cruzamento. [Curvas](Turns-pt-BR) explica o que cada valor significa. Curvas a menos de 25 metros uma da outra contam como uma, então atravessar uma avenida com canteiro é uma curva à esquerda, e não duas.

## Exemplo

Escreve uma curva do jeito que um motorista lê.

```pawn
static const gTurnText[A3D_TURN][] = {
    "Continue",
    "Keep left",
    "Turn left",
    "Turn sharp left",
    "Keep right",
    "Turn right",
    "Turn sharp right",
    "Turn back"
};

stock DescribeTurn(Route:routeid, index, text[], size = sizeof (text)) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:distance,
        A3D_TURN:turn = A3D_GetRouteTurn(routeid, index, x, y, z, distance)
    ;

    format(text, size, "%s after %.0f metres", gTurnText[turn], distance);
}
```

## Relacionadas

- [A3D_GetRouteTurnCount](A3D_GetRouteTurnCount-pt-BR): Quantidade de curvas de uma rota.
- [A3D_GetRouteProgress](A3D_GetRouteProgress-pt-BR): Acha onde um ponto está ao longo de uma rota: a distância que falta, a distância até a rota e a próxima curva.
