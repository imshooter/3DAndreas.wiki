[English](A3D_FindRoute) | [Español](A3D_FindRoute-es) | **Português** | [Русский](A3D_FindRoute-ru)

Acha a melhor rota entre dois pontos pelos caminhos do jogo.

Cada ponta vai para o ponto mais próximo de um caminho que a rota pode usar, dentro de `reach`. A altura conta em dobro, então uma estrada numa ponte lá em cima fica mais longe que uma estrada do lado. Quando os caminhos mais próximos não se ligam, as pontas vão para os caminhos mais próximos da rede principal. A rota guarda os pontos e as curvas até a `A3D_DestroyRoute`, ou até o script ser descarregado.

A `A3D_ROUTE_FASTEST` pega a de menor tempo e a `A3D_ROUTE_SHORTEST`, a de menor distância. A `A3D_ROUTE_ANY_WAY` pega a de menor tempo andando nas ruas de mão única nos dois sentidos, como fazem os serviços de emergência. A `A3D_ROUTE_TRAFFIC` fica nas estradas por onde o trânsito do jogo anda, o que deixa de fora estradas de terra, trilhas e becos. A `A3D_ROUTE_BOAT` fica nas faixas para barcos, e a `A3D_ROUTE_WALK`, nos caminhos para pedestres, ou nas estradas onde eles não existem. Com a malha de navegação, uma caminhada de menos de 500 metros vai pelo caminho mais curto na malha, e uma mais longa anda na malha do início até os caminhos, e dos caminhos até o fim.

```pawn
native Route:A3D_FindRoute(
    Float:fromX,
    Float:fromY,
    Float:fromZ,
    Float:toX,
    Float:toY,
    Float:toZ,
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
| `A3D_ROUTE:type` | Como a rota pesa os caminhos. | `A3D_ROUTE_FASTEST` |
| `Float:heading` | Direção para onde o veículo aponta no início, como o `GetVehicleZAngle` dá, ou `-1.0` para nenhuma. Começar na contramão custa um retorno. | `-1.0` |
| `Float:reach` | A que distância de cada ponta procurar um caminho, em metros. | `300.0` |

## Retorno

- A rota.
- `INVALID_ROUTE_ID` quando nenhum caminho está ao alcance ou as pontas não estão ligadas.

## Observações

A rota é encontrada na hora, dentro da native, em algumas dezenas de microssegundos para uma rota de um lado a outro do mapa. Não há thread nem callback para esperar. No primeiro segundo depois que o servidor inicia, enquanto as [hierarquias de contração](Routes-pt-BR) são montadas, uma rota leva cerca de um milissegundo e sai igual.

Cada ponta vai para o ponto mais próximo de uma estrada ou de um caminho, na linha entre os nós dele, então uma rota começa ao lado do jogador e termina ao lado do destino. Os pontos da rota são os dos caminhos que ela segue, de onde o início encontra eles até onde o fim encontra. Uma caminhada com a [malha de navegação](Navigation-Mesh-pt-BR) também anda do início até os caminhos e dos caminhos até o fim.

O `heading` importa para um veículo que já está andando. Um carro virado para o lado errado faz o retorno primeiro, e a rota avisa isso com uma curva `A3D_TURN_BACK` no primeiro ponto. Veja [Curvas](Turns-pt-BR).

A rota pertence ao script que a encontrou, e é destruída quando esse script é descarregado. Cada rota guarda os pontos dela, então destrua as rotas que não forem mais necessárias.

## Exemplo

Leva um jogador até um lugar com uma linha no radar, pela estrada se ele estiver num veículo e a pé se não estiver.

```pawn
stock bool:LeadPlayer(playerid, Float:x, Float:y, Float:z) {
    new
        Float:fromX,
        Float:fromY,
        Float:fromZ,
        Float:heading = -1.0,
        vehicleid = GetPlayerVehicleID(playerid),
        Route:routeid,
        Route:shown = A3D_GetPlayerRoute(playerid)
    ;

    GetPlayerPos(playerid, fromX, fromY, fromZ);

    if (vehicleid != 0) {
        GetVehicleZAngle(vehicleid, heading);
    }

    routeid = A3D_FindRoute(
        fromX,
        fromY,
        fromZ,

        x,
        y,
        z,

        vehicleid != 0 ? A3D_ROUTE_FASTEST : A3D_ROUTE_WALK,
        heading
    );

    if (routeid == INVALID_ROUTE_ID) {
        return false;
    }

    A3D_ShowRouteForPlayer(playerid, routeid);
    A3D_DestroyRoute(shown);

    return true;
}
```

## Relacionadas

- [A3D_DestroyRoute](A3D_DestroyRoute-pt-BR): Destrói uma rota e esconde ela dos jogadores para quem ela aparece.
- [A3D_MeasureRoute](A3D_MeasureRoute-pt-BR): Mede a melhor rota entre dois pontos sem guardar ela, o que é mais rápido que encontrá-la.
- [A3D_GetRoutePoints](A3D_GetRoutePoints-pt-BR): Copia pontos de uma rota para três arrays.
- [A3D_ShowRouteForPlayer](A3D_ShowRouteForPlayer-pt-BR): Mostra uma rota no radar e no mapa de um jogador como uma linha que avança conforme ele anda.
- [A3D_GetRouteProgress](A3D_GetRouteProgress-pt-BR): Acha onde um ponto está ao longo de uma rota: a distância que falta, a distância até a rota e a próxima curva.
