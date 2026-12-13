[English](A3D_OnRouteArrived) | **Español** | [Português](A3D_OnRouteArrived-pt-BR) | [Русский](A3D_OnRouteArrived-ru)

Un jugador llegó al final de la ruta que se le muestra. La ruta sigue en el mapa hasta que se oculta o se destruye.

```pawn
public A3D_OnRouteArrived(playerid, Route:routeid)
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `playerid` | Jugador que llegó. |
| `Route:routeid` | Ruta que siguió. |

## Observaciones

Un jugador llegó cuando el final de la ruta está a menos de 15 metros por delante de él a lo largo de la ruta y él está a menos de 30 metros de la ruta. El callback llega una vez cada vez que se muestra la ruta, en el script que la encontró, y su valor de retorno no se usa. La ruta sigue en el mapa hasta que un script la oculta o la destruye.

## Ejemplo

```pawn
public A3D_OnRouteArrived(playerid, Route:routeid) {
    A3D_DestroyRoute(routeid);
    GameTextForPlayer(playerid, "~g~You arrived", 3000, 3);

    return 1;
}
```

## Relacionado

- [A3D_ShowRouteForPlayer](A3D_ShowRouteForPlayer-es): Muestra una ruta en el radar y en el mapa de un jugador como una línea que avanza con él.
- [A3D_OnRouteLeft](A3D_OnRouteLeft-es): Un jugador se desvió de la ruta que se le muestra.
- [A3D_GetRouteProgress](A3D_GetRouteProgress-es): Encuentra dónde está un punto a lo largo de una ruta: la distancia que falta, la distancia a la ruta y el próximo giro.
