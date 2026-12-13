[English](A3D_MeasureRoute) | [Español](A3D_MeasureRoute-es) | **Português** | [Русский](A3D_MeasureRoute-ru)

Mede a melhor rota entre dois pontos sem guardar ela, o que é mais rápido que encontrá-la.

```pawn
native bool:A3D_MeasureRoute(
    Float:fromX,
    Float:fromY,
    Float:fromZ,
    Float:toX,
    Float:toY,
    Float:toZ,
    &Float:length,
    &Float:time,
    A3D_ROUTE:type = A3D_ROUTE_FASTEST,
    Float:heading = -1.0,
    Float:reach = 300.0
);
```

## Parâmetros

| Parâmetro | Descrição | Padrão |
| --- | --- | --- |
| `Float:fromX` | Início no eixo X. |  |
| `Float:fromY` | Início no eixo Y. |  |
| `Float:fromZ` | Início no eixo Z. |  |
| `Float:toX` | Fim no eixo X. |  |
| `Float:toY` | Fim no eixo Y. |  |
| `Float:toZ` | Fim no eixo Z. |  |
| `&Float:length` | Comprimento da rota, em metros. |  |
| `&Float:time` | Tempo que a rota leva, em segundos. |  |
| `A3D_ROUTE:type` | Como a rota pesa os caminhos. | `A3D_ROUTE_FASTEST` |
| `Float:heading` | Direção para onde o veículo aponta no início, ou `-1.0` para nenhuma. | `-1.0` |
| `Float:reach` | A que distância de cada ponta procurar um caminho, em metros. | `300.0` |

## Retorno

- `true` quando uma rota foi encontrada.
- `false` quando nenhum caminho está ao alcance ou as pontas não estão ligadas.

## Observações

Ela acha a rota como a [A3D_FindRoute](A3D_FindRoute-pt-BR), mas não guarda pontos, o que a deixa umas três vezes mais rápida. Serve para preços, rankings e checagens que só precisam de um número.

## Exemplo

Diz o preço e o tempo de uma corrida de táxi antes de ela começar.

```pawn
stock QuoteFare(playerid, Float:x, Float:y, Float:z) {
    new
        Float:fromX,
        Float:fromY,
        Float:fromZ,
        Float:length,
        Float:time
    ;

    GetPlayerPos(playerid, fromX, fromY, fromZ);

    if (!A3D_MeasureRoute(fromX, fromY, fromZ, x, y, z, length, time)) {
        SendClientMessage(playerid, -1, "No road leads there.");

        return;
    }

    SendClientMessage(
        playerid,
        -1,
        "The ride costs $%i and takes about %i minutes.",
        50 + floatround(length / 20.0),
        floatround(time / 60.0, floatround_ceil)
    );
}
```

## Relacionadas

- [A3D_FindRoute](A3D_FindRoute-pt-BR): Acha a melhor rota entre dois pontos pelos caminhos do jogo.
- [A3D_FindNearestByRoute](A3D_FindNearestByRoute-pt-BR): Acha qual de vários pontos a melhor rota a partir de um ponto alcança primeiro, como o hospital mais perto pela estrada, e não em linha reta.
- [A3D_GetRouteLength](A3D_GetRouteLength-pt-BR): Comprimento de uma rota, em metros.
