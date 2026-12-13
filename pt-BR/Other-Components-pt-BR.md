[English](Other-Components) | [Español](Other-Components-es) | **Português** | [Русский](Other-Components-ru)

Outros componentes do open.mp podem usar o mapa e os corpos do 3DAndreas em C++, pelo `include/3DAndreas.hpp`. Um componente de dano pode checar se há paredes entre um atirador e o alvo, um anticheat pode saber se um jogador está dentro do mapa, e um componente de NPCs pode achar o chão embaixo de um ponto, sem passar pelo Pawn.

```cpp
#include "3DAndreas.hpp"

A3D::IComponent3DAndreas* physics = nullptr;

void onInit(IComponentList* components) override {
	physics = components->queryComponent<A3D::IComponent3DAndreas>();
}

bool canSee(Vector3 from, Vector3 to) {
	return physics == nullptr || physics->isLineOfSight(from, to, -1, A3D::CollideMap | A3D::CollideObjects);
}
```

O `queryComponent` devolve `nullptr` quando o 3DAndreas não está carregado, então o outro componente continua funcionando sem ele.

## Chamadas

| Chamada | O que faz |
| --- | --- |
| `isLineOfSight(from, to, world, flags)` | Se não há nada dos tipos em `flags` entre dois pontos. |
| `castRay(from, to, world, flags, hit)` | A primeira coisa que um segmento toca: o ponto, o lado da superfície virado para o raio, o que é, o id no Pawn e a superfície. |
| `findGround(point, depth, world, flags, z)` | A altura da primeira superfície embaixo de um ponto, no máximo `depth` abaixo dele. O mapa é lido das colunas do chão desde a 0.8.6. |
| `findWalkPath(from, to, points, size, partial)` | Os cantos da caminhada mais curta na malha de navegação entre dois pontos no chão, no máximo `size` deles, o primeiro onde ela começa. Com `partial`, uma caminhada que não chega ao fim vai até o ponto alcançável mais perto dele. Devolve `0` até a malha ser lida, e nunca espera por ela. Desde a 0.8.2. |
| `castRayAll(from, to, world, interior, flags, hits, size)` | Tudo dos tipos em `flags` que um segmento toca, do mais perto para o mais longe, no máximo `size` acertos, num interior ou em `-1` para todos. Um acerto no mapa tem o modelo como `id`. Desde a 0.8.3. |
| `getMaterialFlags(material)` | Os flags de uma superfície do jogo, como a página [Superfícies](Surfaces-pt-BR) lista, ou `0` para uma desconhecida. Desde a 0.8.3. |
| `hasModelPhysics(model)` | Se um modelo do mapa é dos que o jogo derruba ou abre, como cercas, postes e portas. Desde a 0.8.3. |
| `isPointInsideMap(point, world, interior, depth)` | Se um ponto está dentro da colisão do mapa, num interior ou em `-1` para todos, com a profundidade abaixo do topo da colisão em `depth`, `0.0` dentro de uma parte maciça. Desde a 0.8.3. |

`world` é um mundo virtual, ou `-1` para todos. `flags` recebe os valores de [Filtros de colisão](Collision-Flags-pt-BR), que o `A3D::Collide` nomeia em C++. `hit.type` recebe os valores de [Tipos de acerto](Hit-Types-pt-BR), que o `A3D::Hit` nomeia, e o `getMaterialFlags`, os flags que o `A3D::Material` nomeia. As outras chamadas checam todos os interiores.

A interface só cresce no fim, então um componente compilado com uma cópia mais antiga do header continua funcionando. Uma chamada adicionada depois diz a versão em que entrou, e um componente que a usa confere antes se o `componentVersion()` é pelo menos essa versão, porque um 3DAndreas mais antigo não tem essa chamada.

Cada chamada lê o mundo que o servidor avança na thread principal, então ela é feita nessa thread: num tick, num evento ou numa native, nunca numa thread de trabalho.
