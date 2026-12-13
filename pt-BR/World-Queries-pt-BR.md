[English](World-Queries) | [Español](World-Queries-es) | **Português** | [Русский](World-Queries-ru)

As consultas fazem uma pergunta ao mundo e respondem na hora, dentro da native. Elas enxergam os mesmos corpos que a simulação: o mapa, os objetos com física, os objetos estáticos, os jogadores a pé, os veículos e os atores.

| Pergunta | Natives |
| --- | --- |
| O que um segmento acerta? | [A3D_RayCast](A3D_RayCast-pt-BR), [A3D_RayCastNormal](A3D_RayCastNormal-pt-BR), [A3D_RayCastAll](A3D_RayCastAll-pt-BR) |
| O caminho está livre? | [A3D_IsLineOfSight](A3D_IsLineOfSight-pt-BR) |
| Onde fica o chão? | [A3D_FindGround](A3D_FindGround-pt-BR), [A3D_FindRandomPoint](A3D_FindRandomPoint-pt-BR) |
| Onde algo com tamanho para? | [A3D_SweepSphere](A3D_SweepSphere-pt-BR), [A3D_SweepModel](A3D_SweepModel-pt-BR), [A3D_PredictTrajectory](A3D_PredictTrajectory-pt-BR) |
| Como um objeto fica apoiado no chão? | [A3D_GetModelRestRotation](A3D_GetModelRestRotation-pt-BR), [A3D_GetModelVisualBox](A3D_GetModelVisualBox-pt-BR), [A3D_SweepModel](A3D_SweepModel-pt-BR) |
| O que está dentro de uma forma? | [A3D_OverlapSphere](A3D_OverlapSphere-pt-BR), [A3D_OverlapBox](A3D_OverlapBox-pt-BR), [A3D_OverlapModel](A3D_OverlapModel-pt-BR), [A3D_IsModelColliding](A3D_IsModelColliding-pt-BR) |
| Quem está por perto? | [A3D_GetPlayersInSphere](A3D_GetPlayersInSphere-pt-BR), [A3D_GetPlayersInCone](A3D_GetPlayersInCone-pt-BR), [A3D_GetVehiclesInSphere](A3D_GetVehiclesInSphere-pt-BR), [A3D_GetActorsInSphere](A3D_GetActorsInSphere-pt-BR), [A3D_GetActorsInCone](A3D_GetActorsInCone-pt-BR) |
| Para o que um jogador está olhando? | [A3D_GetPlayerTarget](A3D_GetPlayerTarget-pt-BR), [A3D_GetScreenTarget](A3D_GetScreenTarget-pt-BR) |
| Um ponto está dentro do mapa? | [A3D_IsPointInsideMap](A3D_IsPointInsideMap-pt-BR) |

## O que uma consulta pode acertar

`flags` escolhe os tipos de corpo que uma consulta enxerga. Veja [Filtros de colisão](Collision-Flags-pt-BR).

- Raios, varreduras e sobreposições enxergam `A3D_COLLIDE_ALL` por padrão: o mapa, os objetos com física, os objetos estáticos, os jogadores, os veículos e os atores.
- A [A3D_IsLineOfSight](A3D_IsLineOfSight-pt-BR) e a [A3D_FindGround](A3D_FindGround-pt-BR) enxergam o mapa e os objetos estáticos por padrão.
- A água só conta com `A3D_COLLIDE_WATER`. Com ele, os raios param na superfície. Sem ele, chegam ao fundo.

`worldid` escolhe o mundo virtual. `-1` enxerga os corpos de todos os mundos. Um mundo enxerga os próprios corpos e os de todos os mundos, e não enxerga os objetos do mapa removidos nele com a [A3D_RemoveBuilding](A3D_RemoveBuilding-pt-BR).

## Como os corpos são acertados

- A colisão do jogo tem um lado só, então as faces do mapa são acertadas pelos dois lados. Um raio que sai de dentro de um prédio bate nas paredes dele.
- Esferas, caixas, cápsulas e as caixas dos veículos são maciças. Um raio que começa dentro de uma sai sem enxergá-la, o que permite começar um raio na posição de um jogador sem acertar esse jogador. As sobreposições acham elas sempre que encostam na forma.
- As zonas nunca são acertadas.
- Os jogadores só são cápsulas enquanto estão a pé. Um jogador num veículo está dentro da caixa do veículo.

## A resposta

Um acerto dá o ponto, o que foi acertado e a superfície. Algumas natives também dão a normal da superfície, virada para o início da consulta.

| `type` | `hitid` |
| --- | --- |
| `A3D_HIT_MAP` | O modelo do objeto do mapa |
| `A3D_HIT_OBJECT` | O objeto com física |
| `A3D_HIT_STATIC` | O objeto estático |
| `A3D_HIT_PLAYER` | O jogador |
| `A3D_HIT_VEHICLE` | O veículo |
| `A3D_HIT_WATER` | `0` |
| `A3D_HIT_ACTOR` | O ator |

`material` é a superfície do jogo no ponto, de `0` a `178`. Jogadores e atores têm `PED`, veículos `CAR`, esferas e caixas dos scripts `DEFAULT`, e a água `0`. Veja [Tipos de acerto](Hit-Types-pt-BR) e [Superfícies](Surfaces-pt-BR).

## Precisão

Os pontos são exatos ao milímetro no mapa inteiro. O Jolt resolve o acerto numa forma redonda em precisão simples, que erra cerca de um centímetro num raio de mais de um quilômetro. Por isso, um acerto numa esfera, cápsula ou cilindro a mais de 50 metros é lançado de novo num trecho de dois metros em volta dele.

## Custo

| Consulta | Tempo por chamada |
| --- | --- |
| Um raio de 100 metros | 1,6 µs |
| Uma linha de visão de 100 metros | 1,4 µs |
| O chão embaixo de um ponto | 1,8 µs |
| Um raio que devolve todos os acertos | 9 µs |
| Um teste de colisão de modelo | 2 µs |
| Um cone de jogadores com linha de visão | 2,4 µs |
| Um arremesso que cai a 60 metros | 60 µs |

Medido num mesmo computador. Veja [Desempenho](Performance-pt-BR).
