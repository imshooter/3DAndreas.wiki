[English](A3D_GetRouteProgress) | **Español** | [Português](A3D_GetRouteProgress-pt-BR) | [Русский](A3D_GetRouteProgress-ru)

Encuentra dónde está un punto a lo largo de una ruta: la distancia que falta, la distancia a la ruta y el próximo giro.

El punto va a la parte más cercana de la ruta y, donde la ruta pasa dos veces por un lugar, a la parte más cercana a donde lo dejó la última llamada. Una distancia a la ruta que no para de crecer significa que el jugador tomó otro camino, y una ruta nueva desde donde está lo trae de vuelta.

```pawn
native bool:A3D_GetRouteProgress(
    Route:routeid,
    Float:x,
    Float:y,
    Float:z,
    &Float:remaining,
    &Float:away = 0.0,
    &next = 0,
    &A3D_TURN:turn = A3D_TURN_NONE,
    &Float:turnDistance = 0.0
);
```

## Parámetros

| Parámetro | Descripción | Por defecto |
| --- | --- | --- |
| `Route:routeid` | Ruta que se sigue. |  |
| `Float:x` | Punto en el eje X. |  |
| `Float:y` | Punto en el eje Y. |  |
| `Float:z` | Punto en el eje Z. |  |
| `&Float:remaining` | Distancia que falta hasta el final de la ruta, en metros. |  |
| `&Float:away` | Distancia del punto a la ruta. | `0.0` |
| `&next` | Índice del siguiente punto de la ruta. | `0` |
| `&A3D_TURN:turn` | El próximo giro, o `A3D_TURN_NONE` si no queda ninguno. | `A3D_TURN_NONE` |
| `&Float:turnDistance` | Distancia hasta el próximo giro, o hasta el final si no queda ninguno. | `0.0` |

## Devuelve

- `true` si la ruta existe.
- `false` si no existe.

## Observaciones

Esto es lo que pregunta un GPS más o menos cada segundo. `remaining` y el próximo giro dan lo que lee el jugador, y un `away` que crece indica que tomó otro camino. [A3D_ShowRouteForPlayer](A3D_ShowRouteForPlayer-es) hace lo mismo por su cuenta con la ruta que muestra, y llama a [A3D_OnRouteLeft](A3D_OnRouteLeft-es) y [A3D_OnRouteArrived](A3D_OnRouteArrived-es).

La búsqueda empieza alrededor de la parte de la ruta que encontró la última llamada, así que cuesta unos pocos microsegundos sea cual sea la longitud de la ruta.

## Ejemplo

Escribe el próximo giro en un text draw del jugador.

```pawn
stock UpdateDirections(playerid, Route:routeid, PlayerText:text) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:remaining,
        Float:away,
        next,
        A3D_TURN:turn,
        Float:turnDistance
    ;

    GetPlayerPos(playerid, x, y, z);
    A3D_GetRouteProgress(routeid, x, y, z, remaining, away, next, turn, turnDistance);

    if (turn == A3D_TURN_NONE) {
        PlayerTextDrawSetString(playerid, text, "Arrive in %i m", floatround(remaining));

        return;
    }

    PlayerTextDrawSetString(
        playerid,
        text,
        "Turn in %i m, %.1f km to go",
        floatround(turnDistance),
        remaining / 1000.0
    );
}
```

## Relacionado

- [A3D_GetRouteTurn](A3D_GetRouteTurn-es): Lee un giro de una ruta, en un cruce donde se encuentran más de dos caminos.
- [A3D_ShowRouteForPlayer](A3D_ShowRouteForPlayer-es): Muestra una ruta en el radar y en el mapa de un jugador como una línea que avanza con él.
- [A3D_OnRouteLeft](A3D_OnRouteLeft-es): Un jugador se desvió de la ruta que se le muestra.
- [A3D_OnRouteArrived](A3D_OnRouteArrived-es): Un jugador llegó al final de la ruta que se le muestra. La ruta sigue en el mapa hasta que se oculta o se destruye.
