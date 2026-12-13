[English](Turns) | [Español](Turns-es) | **Português** | [Русский](Turns-ru)

A [A3D_GetRouteTurn](A3D_GetRouteTurn-pt-BR) e a [A3D_GetRouteProgress](A3D_GetRouteProgress-pt-BR) dão as curvas de uma rota como um `A3D_TURN`, pelo ângulo entre a estrada antes do cruzamento e a estrada depois dele.

| Curva | Valor | Ângulo |
| --- | --- | --- |
| `A3D_TURN_NONE` | `0` | Não sobra nenhuma curva, o próximo é o fim |
| `A3D_TURN_SLIGHT_LEFT` | `1` | De 25 a 60 graus para a esquerda |
| `A3D_TURN_LEFT` | `2` | De 60 a 120 graus para a esquerda |
| `A3D_TURN_SHARP_LEFT` | `3` | De 120 a 160 graus para a esquerda |
| `A3D_TURN_SLIGHT_RIGHT` | `4` | De 25 a 60 graus para a direita |
| `A3D_TURN_RIGHT` | `5` | De 60 a 120 graus para a direita |
| `A3D_TURN_SHARP_RIGHT` | `6` | De 120 a 160 graus para a direita |
| `A3D_TURN_BACK` | `7` | Mais de 160 graus, ou fazer o retorno |

## Quais curvas contam

- Só os cruzamentos onde mais de dois caminhos se encontram dão curvas, além do retorno. Uma estrada que faz curva entre cruzamentos, por mais fechada que seja, não dá nenhuma.
- Uma mudança de menos de 25 graus é seguir em frente, e não dá curva.
- Curvas a menos de 25 metros uma da outra contam como uma, com os ângulos somados. Atravessar uma avenida com canteiro para virar à esquerda é uma curva à esquerda, e não uma à esquerda e outra à direita.
- Uma rota que começa contra o `heading` da [A3D_FindRoute](A3D_FindRoute-pt-BR) começa com `A3D_TURN_BACK` no primeiro ponto.

## Quanto custam

As rotas para veículos pagam cada curva durante a busca: dois segundos para a direita, cinco para a esquerda e trinta para o retorno. Virar à direita é mais barato porque não cruza nenhuma faixa do trânsito que vem no sentido contrário. Seguir em frente não custa nada, e uma curva de menos de 30 graus conta como seguir em frente. Veja [Tipos de rota](Route-Types-pt-BR).
