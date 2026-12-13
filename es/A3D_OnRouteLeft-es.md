[English](A3D_OnRouteLeft) | **Español** | [Português](A3D_OnRouteLeft-pt-BR) | [Русский](A3D_OnRouteLeft-ru)

Un jugador se desvió de la ruta que se le muestra.

Un jugador se desvía cuando está 30 metros más lejos de la ruta que lo más cerca que estuvo de ella. Así, una ruta mostrada a un jugador que está lejos de ella, como en un estacionamiento junto a la carretera, espera a que se aleje. No vuelve a llamarse hasta que regresa a menos de 15 metros de esa distancia.

```pawn
public A3D_OnRouteLeft(playerid, Route:routeid, Float:distance)
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `playerid` | Jugador que se desvió. |
| `Route:routeid` | Ruta que dejó. |
| `Float:distance` | Distancia del jugador a la ruta. |

## Observaciones

El componente comprueba cinco veces por segundo. El callback llega una vez cuando el jugador está 30 metros más lejos de la ruta que lo más cerca que estuvo de ella, y no vuelve a llegar hasta que regresa a menos de 15 metros de esa distancia. Así, una ruta mostrada a un jugador que está lejos de ella, como en un estacionamiento junto a la carretera, espera a que se aleje en lugar de llamarlo enseguida. Una ruta nueva desde donde está el jugador, como la que calcula un GPS, lo trae de vuelta. Se llama en el script que encontró la ruta.

## Ejemplo

Vuelve a buscar el camino desde donde se desvió el jugador.

```pawn
static
    Float:gDestination[MAX_PLAYERS][3]
;

public A3D_OnRouteLeft(playerid, Route:routeid, Float:distance) {
    new
        Float:x,
        Float:y,
        Float:z,
        Route:found
    ;

    GetPlayerPos(playerid, x, y, z);
    found = A3D_FindRoute(
        x,
        y,
        z,

        gDestination[playerid][0],
        gDestination[playerid][1],
        gDestination[playerid][2]
    );

    if (found == INVALID_ROUTE_ID) {
        return 1;
    }

    A3D_ShowRouteForPlayer(playerid, found);
    A3D_DestroyRoute(routeid);

    return 1;
}
```

## Relacionado

- [A3D_ShowRouteForPlayer](A3D_ShowRouteForPlayer-es): Muestra una ruta en el radar y en el mapa de un jugador como una línea que avanza con él.
- [A3D_OnRouteArrived](A3D_OnRouteArrived-es): Un jugador llegó al final de la ruta que se le muestra. La ruta sigue en el mapa hasta que se oculta o se destruye.
- [A3D_FindRoute](A3D_FindRoute-es): Encuentra la mejor ruta entre dos puntos por los caminos del juego.
