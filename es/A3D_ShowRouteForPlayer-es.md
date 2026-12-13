[English](A3D_ShowRouteForPlayer) | **Español** | [Português](A3D_ShowRouteForPlayer-pt-BR) | [Русский](A3D_ShowRouteForPlayer-ru)

Muestra una ruta en el radar y en el mapa de un jugador como una línea que avanza con él.

La línea está hecha de gang zones enviadas directamente al cliente del jugador. No son gang zones del servidor, así que no ocupan memoria ni ids allí, solo espacio entre las 1024 gang zones que muestra el cliente. La línea del jugador hasta el final se dibuja completa cuando no necesita más de `squares` gang zones del ancho de la línea. Si no, la mitad dibuja la ruta por delante del jugador sin huecos, y el resto marca el camino más allá con puntos, hasta un punto en el final. Mientras el jugador avanza, solo se envían las gang zones que cambian.

A un jugador se le muestra una ruta a la vez. Una ruta mostrada en lugar de otra del mismo color y ancho conserva las gang zones del tramo que comparten, así que una ruta recalculada desde donde se desvió el jugador envía poco. Muestra la ruta nueva antes de destruir la vieja, o la línea se vuelve a enviar entera. `A3D_OnRouteArrived`, `A3D_OnRouteLeft` y `A3D_OnRouteAdvanced` avisan al script que encontró la ruta cuando el jugador llega al final, se desvía o avanza por ella.

```pawn
native bool:A3D_ShowRouteForPlayer(
    playerid,
    Route:routeid,
    colour = 0x9966FFFF,
    Float:width = 8.0,
    squares = 128
);
```

## Parámetros

| Parámetro | Descripción | Por defecto |
| --- | --- | --- |
| `playerid` | Jugador al que se le muestra la ruta. |  |
| `Route:routeid` | Ruta que se muestra. |  |
| `colour` | Color de la línea, como `0xRRGGBBAA`. | `0x9966FFFF` |
| `Float:width` | Ancho de la línea, en metros. | `8.0` |
| `squares` | Máximo de gang zones que puede usar la línea, hasta `512`. Con un ancho de 8 metros, 128 dibujan una línea completa de un kilómetro y 512, de cuatro kilómetros. | `128` |

## Devuelve

- `true` si se muestra la ruta.
- `false` si el jugador o la ruta no existen.

## Observaciones

Cinco veces por segundo, el componente averigua dónde está el jugador en la ruta y hace avanzar la línea: la parte que queda detrás desaparece, y aparece más del camino por delante. Solo se envían las gang zones que cambian, unas pocas por segundo a la velocidad de un coche.

Los cuadrados miden `width` metros de ancho y están a esa distancia entre sí a lo largo de la ruta. Cuando el resto de la ruta no necesita más de `squares`, se dibuja completo: un kilómetro con los 128 por defecto a 8 metros. Si no, la mitad dibuja el camino por delante sin huecos y el resto marca el camino más allá con puntos, de hasta cuatro anchos de tamaño, hasta un punto en el final, así que el mapa del menú de pausa muestra todo el camino.

Un jugador ve una ruta a la vez, de todos los scripts. Mostrar otra ruta ocupa el lugar de la primera. Cuando las dos tienen el mismo color y ancho, se quedan las gang zones del tramo que comparten, así que una ruta recalculada desde donde se desvió el jugador envía solo lo que cambió. Muestra la ruta nueva antes de destruir la vieja, porque destruir una ruta que se está mostrando oculta su línea. Las gang zones aparecen en el radar y en el mapa, no en el mundo. A los bots nunca se les muestra una ruta.

## Ejemplo

Guía a un jugador hasta el lugar que marca en el mapa.

```pawn
public OnPlayerClickMap(playerid, Float:fX, Float:fY, Float:fZ) {
    new
        Float:x,
        Float:y,
        Float:z,
        Route:routeid,
        Route:shown = A3D_GetPlayerRoute(playerid)
    ;

    GetPlayerPos(playerid, x, y, z);
    routeid = A3D_FindRoute(x, y, z, fX, fY, fZ);

    if (routeid != INVALID_ROUTE_ID) {
        A3D_ShowRouteForPlayer(playerid, routeid, 0xFFCC00FF);
        A3D_DestroyRoute(shown);
    }

    return 1;
}
```

## Relacionado

- [A3D_HideRouteForPlayer](A3D_HideRouteForPlayer-es): Oculta la ruta que se muestra a un jugador.
- [A3D_GetPlayerRoute](A3D_GetPlayerRoute-es): La ruta que se muestra a un jugador.
- [A3D_OnRouteArrived](A3D_OnRouteArrived-es): Un jugador llegó al final de la ruta que se le muestra. La ruta sigue en el mapa hasta que se oculta o se destruye.
- [A3D_OnRouteLeft](A3D_OnRouteLeft-es): Un jugador se desvió de la ruta que se le muestra.
- [A3D_FindRoute](A3D_FindRoute-es): Encuentra la mejor ruta entre dos puntos por los caminos del juego.
