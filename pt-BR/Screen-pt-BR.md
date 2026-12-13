[English](Screen) | [Español](Screen-es) | **Português** | [Русский](Screen-ru)

As natives de tela calculam o que um jogador vê a partir da câmera que o cliente dele envia, e dão posições nas unidades dos text draws.

| Native | Pergunta |
| --- | --- |
| [A3D_WorldToScreen](A3D_WorldToScreen-pt-BR) | Onde um ponto do mundo aparece? |
| [A3D_ScreenToWorld](A3D_ScreenToWorld-pt-BR) | Para onde um ponto da tela aponta? |
| [A3D_GetScreenTarget](A3D_GetScreenTarget-pt-BR) | O que um ponto da tela mostra? |
| [A3D_IsPointOnScreen](A3D_IsPointOnScreen-pt-BR) | Um ponto aparece, e está escondido? |
| [A3D_GetPlayersOnScreen](A3D_GetPlayersOnScreen-pt-BR), [A3D_GetVehiclesOnScreen](A3D_GetVehiclesOnScreen-pt-BR), [A3D_GetActorsOnScreen](A3D_GetActorsOnScreen-pt-BR) | Quem aparece? |

## Coordenadas

A tela tem 640 unidades de largura e 448 de altura, a partir do canto superior esquerdo. São as unidades que todo text draw usa, seja qual for a resolução do jogador. O centro é `320.0`, `224.0`, o ponto para onde a câmera olha.

Um ponto ao lado da tela ganha coordenadas fora dela, abaixo de `0.0` ou acima de `640.0` e `448.0`. Um ponto atrás da câmera não ganha nenhuma.

## A câmera

O cliente envia a câmera junto com os dados de mira, enquanto o jogador está a pé:

- a posição e a direção para onde ela olha;
- o zoom, que o open.mp transforma no campo de visão horizontal: `70` graus normalmente, e até `35` quando uma arma ou a câmera dá zoom;
- a proporção da tela, como `1.33` para 4:3 e `1.78` para 16:9.

A altura da visão sai da largura e da proporção. Sem zoom ou proporção, são usados `70` graus e 4:3. Para um jogador que ainda não enviou uma câmera, todas as natives retornam `false` ou não acham ninguém.

## Limites

- Os dados são os últimos que o cliente enviou, então uma câmera girando rápido fica um pouco atrasada.
- O cliente envia a câmera enquanto o jogador está a pé, então num veículo a última câmera enviada pode ser antiga.
- Os bots do componente de NPCs preenchem o zoom e a proporção com valores próprios, então só um cliente de verdade mostra se uma marca fica no lugar certo da tela.
- Mods que mudam o campo de visão ou esticam a tela afastam o que o jogador vê do que o componente calcula.

## Exemplo

Uma marca que fica em cima de um veículo está na página da [A3D_WorldToScreen](A3D_WorldToScreen-pt-BR). Um ataque aéreo numa grade de células clicáveis está na página da [A3D_GetScreenTarget](A3D_GetScreenTarget-pt-BR).
