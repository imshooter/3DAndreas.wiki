[English](World-Queries) | **Español** | [Português](World-Queries-pt-BR) | [Русский](World-Queries-ru)

Las consultas le hacen una pregunta al mundo y responden enseguida, dentro de la native. Ven los mismos cuerpos que la simulación: el mapa, los objetos con física, los objetos estáticos, los jugadores a pie, los vehículos y los actores.

| Pregunta | Natives |
| --- | --- |
| ¿Qué toca un segmento? | [A3D_RayCast](A3D_RayCast-es), [A3D_RayCastNormal](A3D_RayCastNormal-es), [A3D_RayCastAll](A3D_RayCastAll-es) |
| ¿Está libre el camino? | [A3D_IsLineOfSight](A3D_IsLineOfSight-es) |
| ¿Dónde está el suelo? | [A3D_FindGround](A3D_FindGround-es), [A3D_FindRandomPoint](A3D_FindRandomPoint-es) |
| ¿Dónde se detiene algo que tiene tamaño? | [A3D_SweepSphere](A3D_SweepSphere-es), [A3D_SweepModel](A3D_SweepModel-es), [A3D_PredictTrajectory](A3D_PredictTrajectory-es) |
| ¿Cómo queda apoyado un objeto en el suelo? | [A3D_GetModelRestRotation](A3D_GetModelRestRotation-es), [A3D_GetModelVisualBox](A3D_GetModelVisualBox-es), [A3D_SweepModel](A3D_SweepModel-es) |
| ¿Qué hay dentro de una forma? | [A3D_OverlapSphere](A3D_OverlapSphere-es), [A3D_OverlapBox](A3D_OverlapBox-es), [A3D_OverlapModel](A3D_OverlapModel-es), [A3D_IsModelColliding](A3D_IsModelColliding-es) |
| ¿Quién está cerca? | [A3D_GetPlayersInSphere](A3D_GetPlayersInSphere-es), [A3D_GetPlayersInCone](A3D_GetPlayersInCone-es), [A3D_GetVehiclesInSphere](A3D_GetVehiclesInSphere-es), [A3D_GetActorsInSphere](A3D_GetActorsInSphere-es), [A3D_GetActorsInCone](A3D_GetActorsInCone-es) |
| ¿A qué mira un jugador? | [A3D_GetPlayerTarget](A3D_GetPlayerTarget-es), [A3D_GetScreenTarget](A3D_GetScreenTarget-es) |
| ¿Está un punto dentro del mapa? | [A3D_IsPointInsideMap](A3D_IsPointInsideMap-es) |

## Qué puede tocar una consulta

`flags` elige los tipos de cuerpo que ve una consulta. Consulta [Filtros de colisión](Collision-Flags-es).

- Los rayos, los barridos y los solapamientos ven `A3D_COLLIDE_ALL` por defecto: el mapa, los objetos con física, los objetos estáticos, los jugadores, los vehículos y los actores.
- [A3D_IsLineOfSight](A3D_IsLineOfSight-es) y [A3D_FindGround](A3D_FindGround-es) ven el mapa y los objetos estáticos por defecto.
- El agua solo cuenta con `A3D_COLLIDE_WATER`. Con él, los rayos se detienen en su superficie. Sin él, llegan al fondo.

`worldid` elige el mundo virtual. `-1` ve los cuerpos de todos los mundos. Un mundo ve sus propios cuerpos y los de todos los mundos, y no ve los objetos del mapa quitados en él con [A3D_RemoveBuilding](A3D_RemoveBuilding-es).

## Cómo se tocan los cuerpos

- La colisión del juego tiene una sola cara, así que las caras del mapa se tocan desde ambos lados. Un rayo que sale de dentro de un edificio choca con sus paredes.
- Las esferas, las cajas, las cápsulas y las cajas de los vehículos son macizas. Un rayo que empieza dentro de una sale sin verla, y eso permite que un rayo empiece en la posición de un jugador sin tocar a ese jugador. Los solapamientos las encuentran siempre que tocan la forma.
- Las zonas nunca se tocan.
- Los jugadores solo son cápsulas mientras están a pie. Un jugador dentro de un vehículo está dentro de la caja del vehículo.

## La respuesta

Un impacto da el punto, qué se tocó y su superficie. Algunas natives también dan la normal de la superficie, que mira hacia el inicio de la consulta.

| `type` | `hitid` |
| --- | --- |
| `A3D_HIT_MAP` | El modelo del objeto del mapa |
| `A3D_HIT_OBJECT` | El objeto con física |
| `A3D_HIT_STATIC` | El objeto estático |
| `A3D_HIT_PLAYER` | El jugador |
| `A3D_HIT_VEHICLE` | El vehículo |
| `A3D_HIT_WATER` | `0` |
| `A3D_HIT_ACTOR` | El actor |

`material` es la superficie del juego en ese punto, de `0` a `178`. Los jugadores y los actores tienen `PED`, los vehículos `CAR`, las esferas y cajas de los scripts `DEFAULT`, y el agua `0`. Consulta [Tipos de impacto](Hit-Types-es) y [Superficies](Surfaces-es).

## Precisión

Los puntos son exactos al milímetro en todo el mapa. Jolt resuelve el impacto sobre una forma redonda en precisión simple, que se desvía cerca de un centímetro en un rayo de más de un kilómetro. Por eso, un impacto sobre una esfera, una cápsula o un cilindro a más de 50 metros se vuelve a lanzar en un tramo de dos metros a su alrededor.

## Costo

| Consulta | Tiempo por llamada |
| --- | --- |
| Un rayo de 100 metros | 1,6 µs |
| Una línea de visión de 100 metros | 1,4 µs |
| El suelo bajo un punto | 1,8 µs |
| Un rayo que devuelve todos los impactos | 9 µs |
| Una prueba de colisión de un modelo | 2 µs |
| Un cono de jugadores con línea de visión | 2,4 µs |
| Un lanzamiento que cae a 60 metros | 60 µs |

Medido en un mismo ordenador. Consulta [Rendimiento](Performance-es).
