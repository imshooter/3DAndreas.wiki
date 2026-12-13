[English](Physics-Objects) | [Español](Physics-Objects-es) | **Português** | [Русский](Physics-Objects-ru)

Um objeto com física é um corpo que o componente simula. Os scripts criam três tipos:

| Tipo | Criado com | Se move | O que os jogadores veem |
| --- | --- | --- | --- |
| Objeto móvel | [A3D_CreateObject](A3D_CreateObject-pt-BR), [A3D_CreateSphere](A3D_CreateSphere-pt-BR), [A3D_CreateBox](A3D_CreateBox-pt-BR) | Sim | Um objeto global que o componente move, ou um objeto do streamer |
| Objeto estático | [A3D_CreateStaticObject](A3D_CreateStaticObject-pt-BR), [A3D_CreateStaticBox](A3D_CreateStaticBox-pt-BR), [A3D_CreateStaticCylinder](A3D_CreateStaticCylinder-pt-BR), [A3D_CreateArea](A3D_CreateArea-pt-BR) | Não | Nada |
| Zona | [A3D_CreateZone](A3D_CreateZone-pt-BR), [A3D_CreateZoneSphere](A3D_CreateZoneSphere-pt-BR) | Não | Nada |

Objetos móveis caem, rolam, quicam e empurram uns aos outros. Objetos estáticos ficam parados e barram eles. Zonas não barram nada e avisam quais objetos móveis entram e saem delas.

O mapa do jogo está no mundo desde o início, junto com cada jogador a pé, cada veículo e cada ator.

## Ids

Os três tipos dividem uma mesma série de ids, com a tag `Physic:`. `INVALID_PHYSIC_ID` quer dizer nenhum. Os ids são reaproveitados: o próximo objeto criado depois de um destroy pode pegar o id do destruído. Quando o objeto some, coloque `INVALID_PHYSIC_ID` nas variáveis que guardavam o id dele.

Um objeto pertence ao script que o criou. As callbacks dele são chamadas nesse script, e ele é destruído quando esse script é descarregado. Outros scripts ainda podem usar o id dele.

Cada objeto pode guardar oito números com a [A3D_SetExtra](A3D_SetExtra-pt-BR), como o item que ele representa ou o jogador que arremessou.

## Formas

| Criado com | Forma quando se move | Forma quando é estático |
| --- | --- | --- |
| Um modelo | A forma que o [models.json](Model-Settings-pt-BR) dá, ou a envoltória convexa da colisão, ou a única esfera ou caixa dele | A colisão exata, com a superfície de cada parte |
| Uma esfera, uma caixa ou um cilindro | Essa forma | Essa forma |

Uma envoltória convexa embrulha o modelo como um filme plástico, então um modelo oco se move como um bloco maciço. Um modelo sem colisão no [banco de dados do mapa](Map-Database-pt-BR) só vira objeto móvel se o [models.json](Model-Settings-pt-BR) der uma forma para ele. O arquivo da versão publicada dá forma a bolas, armas e muitos itens.

## O que os jogadores veem

Um objeto móvel criado com um modelo ganha um objeto global desse modelo, que o componente cria e move. Um objeto global aparece em todos os mundos virtuais. Para objetos que pertencem a um só mundo, crie o corpo com o modelo `-1` e dê a ele um objeto do streamer desse mundo com a [A3D_AttachDynamicObject](A3D_AttachDynamicObject-pt-BR).

Objetos estáticos e zonas não mostram nada. Crie você mesmo o objeto que os jogadores veem, no mesmo lugar.

O jogo não sabe nada dos corpos. Os jogadores atravessam caixas estáticas e zonas, e uma bola que acerta um jogador quica nele sem empurrá-lo.

## Como o objeto segue o corpo

O componente nunca envia uma posição a cada passo. Ele envia um movimento, como o `MoveObject` faz, mirando onde o corpo vai estar daqui a `3dandreas.sync_horizon` segundos, ou onde ele para quando vai freando até parar, e girado do jeito que o giro do corpo leva. A partir desse movimento, ele calcula onde os jogadores veem o objeto. Quando a forma do corpo for bater em algo no caminho, o movimento termina onde ela encosta, no momento em que o corpo chega lá. Assim, o objeto que os jogadores veem nunca entra no chão ou numa parede enquanto o próximo movimento está a caminho. Quando o corpo dorme, o objeto é colocado exatamente onde ele parou.

Um novo movimento é enviado quando:

- o objeto que os jogadores veem se afasta do corpo mais que o erro de sincronização, somado ao que o movimento atual ainda precisa percorrer;
- o corpo freia e vai parar antes do ponto para onde o movimento leva o objeto;
- a rotação para a qual o movimento gira não bate mais com a do giro do corpo, por mais que o ângulo que move a ponta do objeto pela distância do erro de sincronização, como quando um caixote cai e para de girar ou uma bola quica;
- ou o movimento terminou e o corpo ainda se move.

Um giro constante, como o de uma bola rolando, não envia mais nada. Um corpo em queda livre mira ao longo da queda, então um caixote caindo custa três ou quatro atualizações por segundo. Um corpo que fica parado recebe o seu movimento em um décimo de segundo. Assim, um caixote que para de girar também para na tela, e um corpo que dorme desliza até onde parou em um décimo de segundo.

No máximo `3dandreas.max_updates` atualizações saem por segundo, 1000 por padrão, primeiro as dos objetos mais distantes dos corpos. Um cliente confirma cada atualização. Passando de `network.acks_limit`, 3000 por segundo, o open.mp avisa, e o jogo desse jogador fica para trás e pode crashar. Por isso, uma chuva de centenas de objetos fica dentro do limite, ao custo de parecer menos exata enquanto dura.

O erro de sincronização é o `3dandreas.sync_error`, `0.1` metro por padrão, e a [A3D_SetSyncError](A3D_SetSyncError-pt-BR) muda o valor para um objeto. Cada atualização chega a cada jogador que vê o objeto, então objetos que precisam parecer exatos custam mais. Uma bola voando reta custa poucas atualizações por segundo, e uma bola quicando custa uma a cada quique. A [A3D_GetStats](A3D_GetStats-pt-BR) conta as atualizações.

## A simulação

O mundo avança em passos fixos, 60 por segundo por padrão. Cada tick do servidor roda os passos pendentes, no máximo quatro. Objetos rápidos são varridos ao longo da trajetória a cada passo, então não atravessam paredes finas.

Um objeto dorme quando se moveu menos de uns três centímetros por segundo durante meio segundo. Um objeto dormindo não custa nada e não envia nada. Nesse momento, a [A3D_OnStopped](A3D_OnStopped-pt-BR) é chamada. Um empurrão, uma batida de algo acordado ou a remoção do que está embaixo dele acorda o objeto de novo. Um objeto que cai abaixo de `3dandreas.floor` é parado ali.

## Valores padrão

| Propriedade | Objetos móveis | Objetos estáticos e zonas | Mapa, jogadores, veículos e atores |
| --- | --- | --- | --- |
| Atrito | `0.5` | `0.5` | `0.2` |
| Quique | `0.3` | `1.0` | `1.0` |
| Amortecimento linear | `0.1` | | |
| Amortecimento angular | `0.3` | | |
| Gravidade | `9.81` | | |
| Colide com | `A3D_COLLIDE_ALL` | Tudo | Tudo |
| Velocidade de colisão | `3dandreas.collision_speed` | | |
| Erro de sincronização | `3dandreas.sync_error` | | |

O atrito de um contato é a raiz quadrada do produto dos dois atritos, e o quique é o produto dos dois quiques.

Um objeto móvel criado pela [A3D_CreateObject](A3D_CreateObject-pt-BR) pega os valores do [models.json](Model-Settings-pt-BR) para o modelo dele. Se não houver, pega uma massa pelo volume e um atrito e um quique pelo material da colisão. Os valores acima são o que sobra quando nenhum dos dois diz nada.

## Jogadores, veículos e atores

- Um jogador a pé é uma cápsula em pé com 1,8 metro de altura e 0,7 de largura, centralizada na posição dele. Um jogador num veículo está dentro da caixa do veículo.
- Um veículo é uma caixa do tamanho do modelo, girada com a rotação que o servidor conhece. `3dandreas.vehicles` em `false` deixa os veículos de fora.
- Um ator é uma cápsula igual à de um jogador.

Eles acompanham o servidor a cada passo. Objetos móveis quicam neles, e as consultas acham eles como `A3D_HIT_PLAYER`, `A3D_HIT_VEHICLE` e `A3D_HIT_ACTOR`. As superfícies deles são `PED` para jogadores e atores e `CAR` para veículos.

Um cliente envia a posição a cada 30 milissegundos mais ou menos, e a simulação avança a cada 17. Entre duas posições, um jogador ou um veículo continua andando com a velocidade que o cliente dele enviou, por no máximo um décimo de segundo. Se fosse movido direto para cada posição, ele ficaria pulando e parando, e um caixote que ele empurra seria chutado ao dobro da velocidade e escorregaria para longe a cada pacote.

Um jogador é um corpo de 80 quilos levado até aquele lugar, nunca mais rápido que o passo dele mais um metro por segundo, e colocado lá de uma vez quando fica um metro para trás. Caixotes presos entre um jogador e outra coisa empurram de volta em vez de serem arremessados, e um jogador que entra numa pilha empurra ela como uma pessoa empurraria. Veículos e atores não podem ser empurrados.

## Mundos virtuais

Um objeto de um mundo colide com os corpos desse mundo e com os de todos os mundos, `-1`. Jogadores, veículos e atores ficam no próprio mundo. O mapa pertence a todos os mundos, menos os objetos do mapa removidos de um mundo com a [A3D_RemoveBuilding](A3D_RemoveBuilding-pt-BR).

## Eventos

- [A3D_OnCollided](A3D_OnCollided-pt-BR): um objeto móvel bateu em algo pelo menos tão rápido quanto a velocidade de colisão dele.
- [A3D_OnStopped](A3D_OnStopped-pt-BR): um objeto móvel ficou em repouso.
- [A3D_OnEntered](A3D_OnEntered-pt-BR) e [A3D_OnLeft](A3D_OnLeft-pt-BR): um objeto móvel entrou numa zona ou saiu dela.

Os eventos são juntados durante um passo e chamados depois dele, no script dono do objeto ou da zona. Destruir objetos dentro deles é seguro.
