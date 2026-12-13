[English](Navigation-Mesh) | [Español](Navigation-Mesh-es) | **Português** | [Русский](Navigation-Mesh-ru)

O `scriptfiles/3dandreas/navmesh.db` diz por onde um pedestre pode andar no mapa inteiro e nos interiores: o chão, os pisos, as escadas, as pontes e os telhados, contornando prédios, paredes e cercas. Ele é opcional. Com ele, as caminhadas começam e terminam onde estão os pontos, as caminhadas curtas pegam o caminho mais curto, e a [A3D_GetNearestWalkPoint](A3D_GetNearestWalkPoint-pt-BR), a [A3D_GetRandomWalkPoint](A3D_GetRandomWalkPoint-pt-BR) e a [A3D_WalkRayCast](A3D_WalkRayCast-pt-BR) respondem. Sem ele, essas natives falham e as caminhadas ficam nos caminhos.

![A malha de navegação em volta da Grove Street](https://raw.githubusercontent.com/imshooter/3DAndreas/main/docs/routes/navmesh.png)

A malha em volta da Grove Street: os polígonos azuis são por onde um pedestre pode andar, os buracos escuros são prédios, paredes e objetos parados, os polígonos mais claros ficam mais altos, e as linhas verdes e laranjas são os caminhos e as estradas do jogo.

## O pedestre

A malha é feita para uma pessoa de 1,8 metro de altura que fica a 35 centímetros das paredes, sobe degraus de até 45 centímetros e sobe rampas de até 45 graus. Água com mais de um metro de profundidade fica de fora, e a água rasa da beira da praia não.

## Memória e carregamento

A versão publicada tem 20.695 blocos de 38,4 metros e 288.276 polígonos, num arquivo de 60 MB. O componente lê o arquivo numa thread própria quando o servidor inicia, em cerca de meio segundo, e o servidor passa a usar uns 65 MB a mais de memória. Uma pergunta feita antes de o arquivo ser lido espera por ele.

## Montando a malha

O `navbuild` é compilado junto com o componente. Ele lê o [banco de dados do mapa](Map-Database-pt-BR) e grava a malha:

```
navbuild world.db navmesh.db --threads 4
```

Ele monta os blocos em quantas threads o `--threads` disser, todos os núcleos se for omitido, e leva cerca de um minuto para o mapa inteiro com quatro threads. Depois, o arquivo vai para `scriptfiles/3dandreas`, ou o `3dandreas.navmesh` aponta para ele. Veja [Configuração](Configuration-pt-BR).

| Opção | Descrição |
| --- | --- |
| `--threads n` | Threads que montam os blocos. |
| `--area minX minY maxX maxY` | Monta só os blocos dentro do retângulo, para um teste rápido. |
| `--cell size` | Tamanho das células em que a colisão é cortada, `0.2` metro por padrão. Células maiores dão um arquivo menor, com menos detalhe perto de paredes e portas. |
| `--detail distance error` | De quanto em quanto a altura é medida num polígono e quanto ela pode se afastar do chão, `4` e `0.5` metros por padrão. |
| `--simplify error length` | Quanto o contorno de um polígono pode se afastar das paredes, e a maior aresta, `2` e `24` metros por padrão. |
| `--region cells` | O lado da menor área mantida, em células, `16` por padrão. Áreas menores, como o topo dos muros, ficam de fora. |
| `--dump file` | Grava os polígonos como texto, para ferramentas que desenham eles. |

## Como é feita

O [Recast](https://github.com/recastnavigation/recastnavigation) corta a colisão do mapa em células de 20 centímetros, mantém as células onde uma pessoa pode ficar em pé e caber, tira as células embaixo de água funda e as muito perto de uma parede, e transforma o resto em polígonos, um bloco de cada vez. Depois, o [Detour](https://github.com/recastnavigation/recastnavigation) acha caminhos pelos polígonos, de bloco em bloco.

## Limites

- A malha é o mapa do jogo. Objetos criados por scripts e prédios removidos com a [A3D_RemoveBuilding](A3D_RemoveBuilding-pt-BR) não mudam ela.
- Os interiores ficam no céu, acima da cidade, e as portas deles não levam a lugar nenhum do mundo, então uma caminhada nunca vai de uma rua para um interior.
- Os telhados estão na malha, mas uma caminhada só chega neles onde há escadas ou rampas subindo.
