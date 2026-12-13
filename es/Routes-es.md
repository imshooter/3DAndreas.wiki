[English](Routes) | **Español** | [Português](Routes-pt-BR) | [Русский](Routes-ru)

3DAndreas encuentra rutas sobre los caminos del juego: las carreteras por las que van los vehículos, los carriles para barcos y los caminos por los que andan los peatones, que la [base de datos del mapa](Map-Database-es) guarda desde la versión 0.7.0. Una ruta se encuentra dentro de la native que la pide, en algunas decenas de microsegundos, sin hilo y sin callback.

![Rutas más rápidas a través de San Andreas](https://raw.githubusercontent.com/imshooter/3DAndreas/main/docs/routes/routes.png)

## La red

El juego tiene 30.587 nodos en sus carreteras y 37.650 en sus caminos para peatones. La mayoría solo lleva de un nodo al siguiente, así que el componente los une en cadenas entre cruces: 2.304 cruces y 3.185 cadenas para las carreteras. Un nodo es un cruce donde se encuentran más de dos caminos, donde una carretera empieza o deja de ser de sentido único, y donde cambia el tipo de carretera.

Cada tramo de carretera sabe cuántos carriles van en cada sentido, por los nodos de navegación del juego, y 11.524 de los 59.620 tramos de las carreteras son de sentido único. Las rutas para vehículos los respetan, salvo `A3D_ROUTE_ANY_WAY`.

Las carreteras son de tres tipos, que fijan las velocidades de los [tipos de ruta](Route-Types-es): autopistas, carreteras por las que va el tráfico del juego, y carreteras por las que no va, como caminos de tierra, pistas, callejones y el final de entradas y estacionamientos. `A3D_ROUTE_TRAFFIC` se queda en las dos primeras.

## Giros

Una ruta pasa de cadena en cadena, y cada cambio en un cruce cuesta tiempo según su ángulo: dos segundos a la derecha, cinco a la izquierda y treinta para dar la vuelta. Así, una ruta no zigzaguea por una cuadrícula de calles donde un camino recto cuesta lo mismo, y solo da la vuelta donde no queda otra, en un callejón sin salida o tras un giro equivocado. [A3D_GetRouteTurn](A3D_GetRouteTurn-es) da los giros que toma un conductor, y [Giros](Turns-es) explica qué significan.

Un vehículo que ya está en marcha pasa su `heading` a [A3D_FindRoute](A3D_FindRoute-es). Empezar en sentido contrario cuesta una vuelta, así que una ruta sigue hacia donde mira el coche salvo que dar la vuelta ahorre más de medio minuto.

## Velocidad

Al arrancar el servidor, el componente construye una jerarquía de contracción para cada tipo de ruta, en un hilo propio, en cerca de un segundo. Una jerarquía añade atajos entre cruces por orden de importancia. Después, una ruta sube desde ambos extremos hasta encontrarse en el medio, y visita un par de cientos de cruces en lugar de miles. Mientras una jerarquía no está lista, sus rutas se encuentran con A* sobre las cadenas, en cerca de un milisegundo, y salen iguales.

| Pregunta | Tiempo |
| --- | --- |
| [A3D_FindRoute](A3D_FindRoute-es) de punta a punta del mapa, con sus puntos | 30 a 50 µs |
| [A3D_MeasureRoute](A3D_MeasureRoute-es) de punta a punta del mapa | 10 a 20 µs |
| [A3D_FindNearestByRoute](A3D_FindNearestByRoute-es) entre 50 lugares | 0,3 ms |
| [A3D_GetNearestPathPoint](A3D_GetNearestPathPoint-es) | 1 a 2 µs |
| [A3D_GetRouteProgress](A3D_GetRouteProgress-es) | 1 a 5 µs |

Cada tipo se comprobó con 500 pares aleatorios frente a A* sobre las cadenas, que siempre encuentra la mejor ruta: las jerarquías dieron el mismo costo todas las veces. [Rendimiento](Performance-es) compara las rutas con un plugin de GPS.

## Lugares en la red

Los extremos de una ruta van al punto más cercano de una carretera o de un camino, sobre la línea entre sus nodos, y no al nodo más cercano. La altura cuenta el doble, así que la carretera bajo un puente queda más lejos que la de al lado.

Algunos trozos de carretera no se conectan con el resto, como un estacionamiento cuya única salida es de sentido único. Cuando las carreteras más cercanas a los dos extremos no se conectan, los extremos van a las carreteras más cercanas de la red principal.

## A pie

`A3D_ROUTE_WALK` sigue los caminos por los que andan los peatones en el juego, y las carreteras donde no los hay, un poco más despacio, para que primero vayan los caminos y al final las autopistas. Los caminos y las carreteras se unen donde los extremos y los cruces de cada uno quedan a menos de 20 metros del otro.

Con la [malla de navegación](Navigation-Mesh-es), una caminata de menos de 500 metros va por el camino más corto a través de plazas, patios y estacionamientos. Una más larga camina sobre la malla desde su inicio hasta los caminos, y desde los caminos hasta su final.

## Mostrar una ruta

[A3D_ShowRouteForPlayer](A3D_ShowRouteForPlayer-es) dibuja una ruta en el radar y en el mapa de un jugador, y hace avanzar la línea con él cinco veces por segundo. La línea está hecha de gang zones enviadas directamente al cliente del jugador, así que no ocupa ninguna gang zone del servidor ni memoria allí. [A3D_OnRouteArrived](A3D_OnRouteArrived-es) y [A3D_OnRouteLeft](A3D_OnRouteLeft-es) avisan al script cuando el jugador llega o se desvía, y [A3D_OnRouteAdvanced](A3D_OnRouteAdvanced-es), cuando cambia el próximo giro o la distancia hasta él.

## Un GPS

[`examples/gps.pwn`](https://github.com/imshooter/3DAndreas/blob/main/examples/gps.pwn), en el repositorio, es un filterscript que hace un GPS con todo esto. Un jugador marca un lugar en el mapa del menú de pausa, una línea lo lleva hasta allí en el radar, el próximo giro aparece en la pantalla, y la ruta se vuelve a calcular cuando se desvía o cuando sube o baja de un vehículo.
