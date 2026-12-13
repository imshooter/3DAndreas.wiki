[English](A3D_DestroyRoute) | **Español** | [Português](A3D_DestroyRoute-pt-BR) | [Русский](A3D_DestroyRoute-ru)

Destruye una ruta y la oculta a los jugadores que la ven.

```pawn
native bool:A3D_DestroyRoute(Route:routeid);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `Route:routeid` | Ruta que se destruye. |

## Devuelve

- `true` si se destruyó la ruta.
- `false` si la ruta no existe.

## Observaciones

Los jugadores a los que se mostraba la ruta dejan de verla, y su id puede pasar a la próxima ruta que se encuentre. Un script que guarda los ids de sus rutas debería volver a ponerlos en `INVALID_ROUTE_ID` al destruirlas. Las rutas de un script se destruyen cuando este se descarga.

## Ejemplo

Olvida la ruta de un jugador que se desconecta.

```pawn
static
    Route:gDelivery[MAX_PLAYERS] = { INVALID_ROUTE_ID, ... }
;

public OnPlayerDisconnect(playerid, reason) {
    A3D_DestroyRoute(gDelivery[playerid]);
    gDelivery[playerid] = INVALID_ROUTE_ID;

    return 1;
}
```

## Relacionado

- [A3D_FindRoute](A3D_FindRoute-es): Encuentra la mejor ruta entre dos puntos por los caminos del juego.
- [A3D_IsValidRoute](A3D_IsValidRoute-es): Si existe una ruta.
- [A3D_HideRouteForPlayer](A3D_HideRouteForPlayer-es): Oculta la ruta que se muestra a un jugador.
