[English](Route-Types) | [Español](Route-Types-es) | **Português** | [Русский](Route-Types-ru)

O `type` da [A3D_FindRoute](A3D_FindRoute-pt-BR) e das outras natives de rotas é um `A3D_ROUTE`, que diz quais caminhos uma rota usa e como ela pesa cada um.

| Tipo | Valor | Caminhos | Mão única | Melhor rota |
| --- | --- | --- | --- | --- |
| `A3D_ROUTE_FASTEST` | `0` | Todas as estradas | Respeitada | A de menor tempo |
| `A3D_ROUTE_SHORTEST` | `1` | Todas as estradas | Respeitada | A de menor distância |
| `A3D_ROUTE_ANY_WAY` | `2` | Todas as estradas | Nos dois sentidos | A de menor tempo |
| `A3D_ROUTE_TRAFFIC` | `3` | As estradas por onde o trânsito do jogo anda | Respeitada | A de menor tempo |
| `A3D_ROUTE_BOAT` | `4` | As faixas para barcos | Nos dois sentidos | A de menor tempo |
| `A3D_ROUTE_WALK` | `5` | Os caminhos para pedestres, e as estradas onde não há caminhos | Nos dois sentidos | A de menor tempo |

## Velocidades

O tempo de uma rota, que a [A3D_GetRouteTime](A3D_GetRouteTime-pt-BR) dá e que as rotas que pesam tempo comparam, vem destas velocidades:

| Caminho | Velocidade |
| --- | --- |
| Rodovia | 36 metros por segundo, 130 km/h |
| Estrada com trânsito | 22 metros por segundo, 79 km/h |
| Estrada sem trânsito | 14 metros por segundo, 50 km/h |
| Faixa para barcos | 15 metros por segundo, 54 km/h |
| A pé | 5 metros por segundo, 18 km/h |

Uma caminhada por uma estrada pesa um quarto a mais que por um caminho para pedestres, e por uma rodovia duas vezes e meia a mais, então as caminhadas ficam nos caminhos sempre que dá. O tempo continua contando elas a 5 metros por segundo.

## Curvas

As rotas para veículos também pagam pelas curvas nos cruzamentos: dois segundos para a direita, cinco para a esquerda e trinta para fazer o retorno. A `A3D_ROUTE_SHORTEST` só paga pelo retorno, como 100 metros. Barcos e caminhadas fazem curvas sem custo. Veja [Curvas](Turns-pt-BR).

## Escolhendo um tipo

- `A3D_ROUTE_FASTEST` é o que um jogador dirigindo espera de um GPS.
- `A3D_ROUTE_SHORTEST` serve para um corredor ou uma tarifa por distância, e pega estradas pequenas para economizar metros.
- `A3D_ROUTE_ANY_WAY` serve para a polícia, a ambulância e os bombeiros.
- `A3D_ROUTE_TRAFFIC` serve para veículos dirigidos por scripts, que devem ficar nas estradas principais.
- `A3D_ROUTE_BOAT` fica na água, entre as faixas por onde os barcos do jogo navegam.
- `A3D_ROUTE_WALK` guia um jogador a pé, e com a [malha de navegação](Navigation-Mesh-pt-BR), de e para qualquer ponto.
