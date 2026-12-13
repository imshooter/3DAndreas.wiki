[English](Installation) | [Español](Installation-es) | **Português** | [Русский](Installation-ru)

## Requisitos

- Um servidor open.mp para Windows ou Linux. O 3DAndreas foi testado com o open.mp 1.6.7 no Windows, Ubuntu 20.04, Debian 12 e Ubuntu 24.04. A versão para Linux precisa da glibc 2.27 ou mais nova.
- Nenhum plugin. O plugin streamer só é preciso para mostrar objetos com física usando objetos do streamer.

## Arquivos

Baixe a versão mais recente em [Releases](https://github.com/imshooter/3DAndreas/releases) e extraia na pasta do servidor:

| Arquivo | Para que serve |
| --- | --- |
| `components/3DAndreas.dll` ou `components/3DAndreas.so` | O componente, para Windows ou Linux. O open.mp carrega todos os componentes da pasta. |
| `qawno/include/3DAndreas.inc` | O include para os scripts. |
| `scriptfiles/3dandreas/world.db` | O [banco de dados do mapa](Map-Database-pt-BR). |
| `scriptfiles/3dandreas/models.json` | A [configuração de modelos](Model-Settings-pt-BR): formas e valores de 203 modelos. |
| `scriptfiles/3dandreas/navmesh.db` | A [malha de navegação](Navigation-Mesh-pt-BR), opcional: por onde um pedestre pode andar. Sem ela, você economiza uns 65 MB de memória. |
| `LICENSE.txt`, `LICENSE-Jolt.txt`, `LICENSE-Recast.txt` | As licenças do 3DAndreas, do Jolt Physics e do Recast e Detour. |

## O include

```pawn
#include <open.mp>
#include <streamer>
#include <3DAndreas>
```

O `streamer` é opcional. Quando um script inclui ele antes do `3DAndreas`, o include adiciona a public que move objetos do streamer para a [A3D_AttachDynamicObject](A3D_AttachDynamicObject-pt-BR).

## A primeira inicialização

Quando o servidor inicia, o componente lê o banco de dados e monta o mapa, depois lê a configuração de modelos e escreve duas linhas. As rotas e a malha de navegação ficam prontas em threads próprias, e uma terceira linha avisa quando isso acontece, cerca de um segundo depois:

```
3DAndreas 0.7.1: 38995 map objects from 11339 models, 307 water polygons and 179 surfaces of scriptfiles/3dandreas/world.db, read in 129 ms and built in 144 ms, 2 threads
3DAndreas 0.7.1: 203 models described by scriptfiles/3dandreas/models.json, read in 1.2 ms
3DAndreas 0.7.1: routes on 2304 road and 10913 path junctions, and 20695 tiles of navigation mesh in 56.9 MB, ready in 0.7 s
```

Sem o `navmesh.db`, a terceira linha termina com `without scriptfiles/3dandreas/navmesh.db`. Um banco de dados montado antes da 0.7.0 não tem caminhos, então não dá rotas.

Dois avisos podem aparecer no lugar:

- `scriptfiles/3dandreas/world.db could not be read, so bodies collide only with each other and with static bodies.` O banco de dados não existe ou está corrompido, e nenhum banco do ColAndreas foi encontrado. Os objetos com física continuam funcionando, mas o mapa fica vazio.
- `... is a ColAndreas database, so hits carry no surface and there is no water.` O componente usou o `scriptfiles/colandreas/ColAndreas.cadb` no lugar. Veja [Banco de dados do mapa](Map-Database-pt-BR).

## Atualizando

Troque o componente e o include, e recompile os scripts para usar o que há de novo. Um script compilado com um include antigo continua funcionando enquanto as natives que ele chama mantiverem os argumentos. Um argumento adicionado no fim de uma native assume o valor padrão nos scripts compilados antes dele.

## Próximos passos

[Configuração](Configuration-pt-BR) lista as configurações. [Objetos com física](Physics-Objects-pt-BR) e [Consultas ao mundo](World-Queries-pt-BR) explicam as duas metades do componente.
