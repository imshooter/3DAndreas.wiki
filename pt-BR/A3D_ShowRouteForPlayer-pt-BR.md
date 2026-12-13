[English](A3D_ShowRouteForPlayer) | [Español](A3D_ShowRouteForPlayer-es) | **Português** | [Русский](A3D_ShowRouteForPlayer-ru)

Mostra uma rota no radar e no mapa de um jogador como uma linha que avança conforme ele anda.

A linha é feita de gang zones enviadas direto para o cliente do jogador. Elas não são gang zones do servidor, então não ocupam memória nem ids lá, só espaço entre as 1024 gang zones que o cliente mostra. A linha do jogador até o fim aparece inteira quando não precisa de mais que `squares` gang zones da largura da linha. Se precisar, metade delas desenha a rota à frente do jogador sem buracos, e o resto marca o caminho mais adiante com pontos, até um ponto no fim. Conforme o jogador anda, só as gang zones que mudam são enviadas.

Um jogador vê uma rota de cada vez. Uma rota mostrada no lugar de outra da mesma cor e largura mantém as gang zones do trecho que as duas dividem, então uma rota recalculada a partir de onde o jogador saiu envia pouca coisa. Mostre a rota nova antes de destruir a velha, ou a linha é enviada inteira de novo. A `A3D_OnRouteArrived`, a `A3D_OnRouteLeft` e a `A3D_OnRouteAdvanced` avisam o script que encontrou a rota quando o jogador chega ao fim, sai dela ou avança por ela.

```pawn
native bool:A3D_ShowRouteForPlayer(
    playerid,
    Route:routeid,
    colour = 0x9966FFFF,
    Float:width = 8.0,
    squares = 128
);
```

## Parâmetros

| Parâmetro | Descrição | Padrão |
| --- | --- | --- |
| `playerid` | Jogador para quem mostrar a rota. |  |
| `Route:routeid` | Rota a mostrar. |  |
| `colour` | Cor da linha, como `0xRRGGBBAA`. | `0x9966FFFF` |
| `Float:width` | Largura da linha, em metros. | `8.0` |
| `squares` | Máximo de gang zones que a linha pode usar, até `512`. Com 8 metros de largura, 128 desenham uma linha inteira de um quilômetro e 512, de quatro quilômetros. | `128` |

## Retorno

- `true` quando a rota é mostrada.
- `false` quando o jogador ou a rota não existem.

## Observações

Cinco vezes por segundo, o componente acha onde o jogador está na rota e faz a linha avançar: a parte que ficou para trás some, e aparece mais do caminho à frente. Só as gang zones que mudam são enviadas, algumas por segundo na velocidade de um carro.

Os quadrados têm `width` metros de largura e ficam a essa distância um do outro ao longo da rota. Quando o resto da rota não precisa de mais que `squares` deles, ele é desenhado inteiro: um quilômetro com os 128 padrão a 8 metros. Se precisar, metade desenha o caminho à frente sem buracos e o resto marca o caminho mais adiante com pontos, de até quatro larguras de tamanho, até um ponto no fim, então o mapa do menu de pausa mostra o caminho inteiro.

Um jogador vê uma rota de cada vez, de todos os scripts. Mostrar outra rota toma o lugar da primeira. Quando as duas têm a mesma cor e largura, as gang zones do trecho que elas dividem ficam, então uma rota recalculada a partir de onde o jogador saiu envia só o que mudou. Mostre a rota nova antes de destruir a velha, porque destruir uma rota que está sendo mostrada esconde a linha dela. As gang zones aparecem no radar e no mapa, não no mundo. Bots nunca veem uma rota.

## Exemplo

Leva um jogador até o lugar que ele marca no mapa.

```pawn
public OnPlayerClickMap(playerid, Float:fX, Float:fY, Float:fZ) {
    new
        Float:x,
        Float:y,
        Float:z,
        Route:routeid,
        Route:shown = A3D_GetPlayerRoute(playerid)
    ;

    GetPlayerPos(playerid, x, y, z);
    routeid = A3D_FindRoute(x, y, z, fX, fY, fZ);

    if (routeid != INVALID_ROUTE_ID) {
        A3D_ShowRouteForPlayer(playerid, routeid, 0xFFCC00FF);
        A3D_DestroyRoute(shown);
    }

    return 1;
}
```

## Relacionadas

- [A3D_HideRouteForPlayer](A3D_HideRouteForPlayer-pt-BR): Esconde a rota mostrada para um jogador.
- [A3D_GetPlayerRoute](A3D_GetPlayerRoute-pt-BR): A rota mostrada para um jogador.
- [A3D_OnRouteArrived](A3D_OnRouteArrived-pt-BR): Um jogador chegou ao fim da rota mostrada para ele. A rota continua no mapa até ser escondida ou destruída.
- [A3D_OnRouteLeft](A3D_OnRouteLeft-pt-BR): Um jogador saiu da rota mostrada para ele.
- [A3D_FindRoute](A3D_FindRoute-pt-BR): Acha a melhor rota entre dois pontos pelos caminhos do jogo.
