[English](A3D_OnRouteAdvanced) | **Español** | [Português](A3D_OnRouteAdvanced-pt-BR) | [Русский](A3D_OnRouteAdvanced-ru)

Un jugador avanzó por la ruta que se le muestra: cambió el próximo giro o la distancia hasta él.

Llega como máximo cinco veces por segundo, cuando cambia el próximo giro o cuando la distancia hasta él pasa por un múltiplo de diez metros, y no llega mientras el jugador está lejos de la ruta. Sirve para un texto que indica el próximo giro sin usar un timer.

```pawn
public A3D_OnRouteAdvanced(
    playerid,
    Route:routeid,
    Float:remaining,
    A3D_TURN:turn,
    Float:turnDistance
)
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `playerid` | Jugador al que se muestra la ruta. |
| `Route:routeid` | Ruta que sigue. |
| `Float:remaining` | Distancia que falta hasta el final de la ruta, en metros. |
| `A3D_TURN:turn` | El próximo giro, o `A3D_TURN_NONE` si lo siguiente es el final. |
| `Float:turnDistance` | Distancia hasta el próximo giro, o hasta el final si no queda ninguno. |

## Observaciones

El componente comprueba cinco veces por segundo y lo llama cuando cambia el próximo giro o cuando la distancia hasta él pasa por un múltiplo de diez metros, así que un texto con el próximo giro no necesita timer. La primera llamada llega en la primera comprobación tras mostrar la ruta, y no llega ninguna mientras el jugador está lejos de la ruta. Se llama en el script que encontró la ruta, y su valor de retorno no se usa.

## Ejemplo

Escribe el próximo giro en un text draw del jugador.

```pawn
static
    PlayerText:gTurnText[MAX_PLAYERS]
;

static const gTurnName[A3D_TURN][] = {
    "Arrive",
    "Keep left",
    "Turn left",
    "Sharp left",
    "Keep right",
    "Turn right",
    "Sharp right",
    "Turn back"
};

public A3D_OnRouteAdvanced(playerid, Route:routeid, Float:remaining, A3D_TURN:turn, Float:turnDistance) {
    PlayerTextDrawSetString(
        playerid,
        gTurnText[playerid],
        "%s in %i m~n~%.1f km to go",
        gTurnName[turn],
        floatround(turnDistance),
        remaining / 1000.0
    );

    return 1;
}
```

## Relacionado

- [A3D_ShowRouteForPlayer](A3D_ShowRouteForPlayer-es): Muestra una ruta en el radar y en el mapa de un jugador como una línea que avanza con él.
- [A3D_GetRouteProgress](A3D_GetRouteProgress-es): Encuentra dónde está un punto a lo largo de una ruta: la distancia que falta, la distancia a la ruta y el próximo giro.
- [A3D_OnRouteLeft](A3D_OnRouteLeft-es): Un jugador se desvió de la ruta que se le muestra.
