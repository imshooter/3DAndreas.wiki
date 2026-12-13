[English](A3D_HideRouteForPlayer) | **Español** | [Português](A3D_HideRouteForPlayer-pt-BR) | [Русский](A3D_HideRouteForPlayer-ru)

Oculta la ruta que se muestra a un jugador.

```pawn
native bool:A3D_HideRouteForPlayer(playerid);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `playerid` | Jugador al que se le oculta. |

## Devuelve

- `true` si se ocultó la ruta.
- `false` si no se le muestra ninguna ruta al jugador.

## Observaciones

La ruta en sí se conserva y se puede volver a mostrar. Destruir una ruta la oculta a todos los que la ven.

## Ejemplo

```pawn
public OnPlayerCommandText(playerid, cmdtext[]) {
    if (strcmp(cmdtext, "/hideroute", true) == 0) {
        A3D_HideRouteForPlayer(playerid);

        return 1;
    }

    return 0;
}
```

## Relacionado

- [A3D_ShowRouteForPlayer](A3D_ShowRouteForPlayer-es): Muestra una ruta en el radar y en el mapa de un jugador como una línea que avanza con él.
- [A3D_DestroyRoute](A3D_DestroyRoute-es): Destruye una ruta y la oculta a los jugadores que la ven.
