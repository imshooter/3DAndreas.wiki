[English](Route-Types) | **Español** | [Português](Route-Types-pt-BR) | [Русский](Route-Types-ru)

El `type` de [A3D_FindRoute](A3D_FindRoute-es) y de las demás natives de rutas es un `A3D_ROUTE`, que dice qué caminos usa una ruta y cómo los pondera.

| Tipo | Valor | Caminos | Calles de sentido único | Mejor ruta |
| --- | --- | --- | --- | --- |
| `A3D_ROUTE_FASTEST` | `0` | Todas las carreteras | Se respetan | La de menos tiempo |
| `A3D_ROUTE_SHORTEST` | `1` | Todas las carreteras | Se respetan | La de menos distancia |
| `A3D_ROUTE_ANY_WAY` | `2` | Todas las carreteras | En ambos sentidos | La de menos tiempo |
| `A3D_ROUTE_TRAFFIC` | `3` | Las carreteras por las que va el tráfico del juego | Se respetan | La de menos tiempo |
| `A3D_ROUTE_BOAT` | `4` | Los carriles para barcos | En ambos sentidos | La de menos tiempo |
| `A3D_ROUTE_WALK` | `5` | Los caminos para peatones, y las carreteras donde no los hay | En ambos sentidos | La de menos tiempo |

## Velocidades

El tiempo de una ruta, que da [A3D_GetRouteTime](A3D_GetRouteTime-es) y que comparan las rutas que ponderan el tiempo, sale de estas velocidades:

| Camino | Velocidad |
| --- | --- |
| Autopista | 36 metros por segundo, 130 km/h |
| Carretera con tráfico | 22 metros por segundo, 79 km/h |
| Carretera sin tráfico | 14 metros por segundo, 50 km/h |
| Carril para barcos | 15 metros por segundo, 54 km/h |
| A pie | 5 metros por segundo, 18 km/h |

Una caminata por una carretera pesa un cuarto más que por un camino para peatones, y por una autopista dos veces y media más, así que las caminatas se quedan en los caminos siempre que pueden. El tiempo las sigue contando a 5 metros por segundo.

## Giros

Las rutas para vehículos también pagan sus giros en los cruces: dos segundos a la derecha, cinco a la izquierda y treinta para dar la vuelta. `A3D_ROUTE_SHORTEST` solo paga por dar la vuelta, como 100 metros. Los barcos y las caminatas giran sin costo. Consulta [Giros](Turns-es).

## Elegir un tipo

- `A3D_ROUTE_FASTEST` es lo que espera de un GPS un jugador que conduce.
- `A3D_ROUTE_SHORTEST` sirve para un corredor o una tarifa por distancia, y toma carreteras pequeñas para ahorrar metros.
- `A3D_ROUTE_ANY_WAY` sirve para la policía, la ambulancia y los bomberos.
- `A3D_ROUTE_TRAFFIC` sirve para vehículos conducidos por scripts, que deben quedarse en las carreteras principales.
- `A3D_ROUTE_BOAT` se queda en el agua, entre los carriles por los que navegan los barcos del juego.
- `A3D_ROUTE_WALK` guía a un jugador a pie, y con la [malla de navegación](Navigation-Mesh-es), desde y hasta cualquier punto.
