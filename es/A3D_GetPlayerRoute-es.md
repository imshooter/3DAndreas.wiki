[English](A3D_GetPlayerRoute) | **Español** | [Português](A3D_GetPlayerRoute-pt-BR) | [Русский](A3D_GetPlayerRoute-ru)

La ruta que se muestra a un jugador.

```pawn
native Route:A3D_GetPlayerRoute(playerid);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `playerid` | Jugador que se comprueba. |

## Devuelve

- La ruta.
- `INVALID_ROUTE_ID` si no se le muestra ninguna ruta al jugador.

## Observaciones

La ruta puede pertenecer a otro script. Una ruta sigue mostrándose después de que el jugador llega, hasta que un script la oculta o la destruye.

## Ejemplo

```pawn
stock bool:IsFollowingRoute(playerid) {
    return A3D_GetPlayerRoute(playerid) != INVALID_ROUTE_ID;
}
```

## Relacionado

- [A3D_ShowRouteForPlayer](A3D_ShowRouteForPlayer-es): Muestra una ruta en el radar y en el mapa de un jugador como una línea que avanza con él.
- [A3D_HideRouteForPlayer](A3D_HideRouteForPlayer-es): Oculta la ruta que se muestra a un jugador.
