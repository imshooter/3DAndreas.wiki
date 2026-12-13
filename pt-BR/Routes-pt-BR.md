[English](Routes) | [Español](Routes-es) | **Português** | [Русский](Routes-ru)

O 3DAndreas acha rotas nos caminhos do jogo: as estradas por onde os veículos andam, as faixas para barcos e os caminhos por onde os pedestres andam, que o [banco de dados do mapa](Map-Database-pt-BR) guarda desde a versão 0.7.0. Uma rota é encontrada dentro da native que pede, em algumas dezenas de microssegundos, sem thread e sem callback.

![Rotas mais rápidas por San Andreas](https://raw.githubusercontent.com/imshooter/3DAndreas/main/docs/routes/routes.png)

## A rede

O jogo tem 30.587 nós nas estradas e 37.650 nos caminhos para pedestres. A maioria só leva de um nó para o próximo, então o componente junta eles em cadeias entre cruzamentos: 2.304 cruzamentos e 3.185 cadeias para as estradas. Um nó é um cruzamento quando mais de dois caminhos se encontram nele, quando uma estrada começa ou deixa de ser mão única, e quando o tipo de estrada muda.

Cada trecho de estrada sabe quantas faixas vão em cada sentido, pelos nós de navegação do jogo, e 11.524 dos 59.620 trechos das estradas são de mão única. As rotas para veículos respeitam isso, menos a `A3D_ROUTE_ANY_WAY`.

As estradas são de três tipos, que definem as velocidades dos [tipos de rota](Route-Types-pt-BR): rodovias, estradas por onde o trânsito do jogo anda, e estradas onde ele não anda, como estradas de terra, trilhas, becos e o fim de entradas e estacionamentos. A `A3D_ROUTE_TRAFFIC` fica nas duas primeiras.

## Curvas

Uma rota passa de cadeia em cadeia, e cada mudança num cruzamento custa tempo pelo ângulo: dois segundos para a direita, cinco para a esquerda e trinta para fazer o retorno. Assim, uma rota não fica em zigue-zague numa grade de ruas onde um caminho reto custa o mesmo, e só faz o retorno quando precisa, num beco sem saída ou depois de uma entrada errada. A [A3D_GetRouteTurn](A3D_GetRouteTurn-pt-BR) dá as curvas que um motorista faz, e [Curvas](Turns-pt-BR) explica o que elas significam.

Um veículo já em movimento passa o `heading` dele para a [A3D_FindRoute](A3D_FindRoute-pt-BR). Começar na contramão custa um retorno, então a rota segue para onde o carro aponta, a não ser que dar a volta economize mais de meio minuto.

## Velocidade

Quando o servidor inicia, o componente monta uma hierarquia de contração para cada tipo de rota, numa thread própria, em cerca de um segundo. Uma hierarquia adiciona atalhos entre cruzamentos por ordem de importância. Depois disso, uma rota sobe pelas duas pontas até se encontrar no meio, e visita umas duzentas encruzilhadas em vez de milhares. Enquanto uma hierarquia não fica pronta, as rotas dela são achadas com A* nas cadeias, em cerca de um milissegundo, e saem iguais.

| Pergunta | Tempo |
| --- | --- |
| [A3D_FindRoute](A3D_FindRoute-pt-BR) de um lado a outro do mapa, com os pontos | 30 a 50 µs |
| [A3D_MeasureRoute](A3D_MeasureRoute-pt-BR) de um lado a outro do mapa | 10 a 20 µs |
| [A3D_FindNearestByRoute](A3D_FindNearestByRoute-pt-BR) entre 50 lugares | 0,3 ms |
| [A3D_GetNearestPathPoint](A3D_GetNearestPathPoint-pt-BR) | 1 a 2 µs |
| [A3D_GetRouteProgress](A3D_GetRouteProgress-pt-BR) | 1 a 5 µs |

Cada tipo foi conferido em 500 pares aleatórios contra o A* nas cadeias, que sempre acha a melhor rota: as hierarquias deram o mesmo custo todas as vezes. [Desempenho](Performance-pt-BR) compara as rotas com um plugin de GPS.

## Lugares na rede

As pontas de uma rota vão para o ponto mais próximo de uma estrada ou de um caminho, na linha entre os nós dele, e não para o nó mais próximo. A altura conta em dobro, então a estrada embaixo de uma ponte fica mais longe que a estrada do lado.

Alguns pedaços de estrada não se ligam ao resto, como um estacionamento cuja única saída é mão única. Quando as estradas mais próximas das duas pontas não se ligam, as pontas vão para as estradas mais próximas da rede principal.

## A pé

A `A3D_ROUTE_WALK` segue os caminhos por onde os pedestres andam no jogo, e as estradas onde não há caminhos, um pouco mais devagar, para que os caminhos venham primeiro e as rodovias por último. Os caminhos e as estradas se ligam onde as pontas e os cruzamentos de um ficam a menos de 20 metros do outro.

Com a [malha de navegação](Navigation-Mesh-pt-BR), uma caminhada de menos de 500 metros vai pelo caminho mais curto por praças, quintais e estacionamentos. Uma mais longa anda na malha do início até os caminhos, e dos caminhos até o fim.

## Mostrando uma rota

A [A3D_ShowRouteForPlayer](A3D_ShowRouteForPlayer-pt-BR) desenha uma rota no radar e no mapa de um jogador, e faz a linha avançar conforme ele anda, cinco vezes por segundo. A linha é feita de gang zones enviadas direto para o cliente do jogador, então ela não ocupa nenhuma gang zone do servidor nem memória nele. A [A3D_OnRouteArrived](A3D_OnRouteArrived-pt-BR) e a [A3D_OnRouteLeft](A3D_OnRouteLeft-pt-BR) avisam o script quando o jogador chega ou sai da rota, e a [A3D_OnRouteAdvanced](A3D_OnRouteAdvanced-pt-BR), quando a próxima curva ou a distância até ela muda.

## Um GPS

O [`examples/gps.pwn`](https://github.com/imshooter/3DAndreas/blob/main/examples/gps.pwn), no repositório, é um filterscript que monta um GPS com tudo isso. Um jogador marca um lugar no mapa do menu de pausa, uma linha leva até lá no radar, a próxima curva aparece na tela, e a rota é calculada de novo quando ele sai dela ou entra e sai de um veículo.
