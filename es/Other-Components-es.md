[English](Other-Components) | **Español** | [Português](Other-Components-pt-BR) | [Русский](Other-Components-ru)

Otros componentes de open.mp pueden usar el mapa y los cuerpos de 3DAndreas en C++, mediante `include/3DAndreas.hpp`. Un componente de daño puede comprobar si hay paredes entre un tirador y su objetivo, un anticheat puede saber si un jugador está dentro del mapa, y un componente de NPC puede encontrar el suelo bajo un punto, sin pasar por Pawn.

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

`queryComponent` devuelve `nullptr` cuando 3DAndreas no está cargado, así el otro componente sigue funcionando sin él.

## Llamadas

| Llamada | Qué hace |
| --- | --- |
| `isLineOfSight(from, to, world, flags)` | Si no hay nada de los tipos de `flags` entre dos puntos. |
| `castRay(from, to, world, flags, hit)` | Lo primero que toca un segmento: su punto, el lado de la superficie que mira al rayo, qué es, su id en Pawn y su superficie. |
| `findGround(point, depth, world, flags, z)` | La altura de la primera superficie bajo un punto, como mucho `depth` por debajo. El mapa se lee de las columnas de suelo desde la 0.8.6. |
| `findWalkPath(from, to, points, size, partial)` | Las esquinas de la caminata más corta sobre la malla de navegación entre dos puntos del suelo, como máximo `size`, la primera donde empieza. Con `partial`, una caminata que no puede llegar al final va al punto alcanzable más cercano a él. Devuelve `0` hasta que se lee la malla, y nunca espera por ella. Desde la 0.8.2. |
| `castRayAll(from, to, world, interior, flags, hits, size)` | Todo lo de los tipos de `flags` que toca un segmento, primero lo más cercano, como máximo `size` impactos, en un interior o en `-1` para todos. Un impacto en el mapa tiene su modelo como `id`. Desde la 0.8.3. |
| `getMaterialFlags(material)` | Los flags de una superficie del juego, como los lista [Superficies](Surfaces-es), o `0` si es desconocida. Desde la 0.8.3. |
| `hasModelPhysics(model)` | Si un modelo del mapa es de los que el juego derriba o abre, como vallas, farolas y puertas. Desde la 0.8.3. |
| `isPointInsideMap(point, world, interior, depth)` | Si un punto está dentro de la colisión del mapa, en un interior o en `-1` para todos, con la profundidad bajo la parte de arriba de la colisión en `depth`, `0.0` dentro de una parte maciza. Desde la 0.8.3. |

`world` es un mundo virtual, o `-1` para todos. `flags` toma los valores de [Filtros de colisión](Collision-Flags-es), que `A3D::Collide` nombra en C++. `hit.type` toma los valores de [Tipos de impacto](Hit-Types-es), que nombra `A3D::Hit`, y `getMaterialFlags`, los flags que nombra `A3D::Material`. Las demás llamadas comprueban todos los interiores.

La interfaz solo crece por el final, así que un componente compilado con una copia más antigua de la cabecera sigue funcionando. Una llamada añadida más tarde indica la versión en la que llegó, y un componente que la usa comprueba antes que `componentVersion()` sea al menos esa versión, porque un 3DAndreas más antiguo no tiene esa llamada.

Cada llamada lee el mundo que el servidor avanza en su hilo principal, así que se hace desde ese hilo: en un tick, un evento o una native, nunca desde un hilo de trabajo.
