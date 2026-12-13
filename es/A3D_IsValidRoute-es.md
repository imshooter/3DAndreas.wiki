[English](A3D_IsValidRoute) | **Español** | [Português](A3D_IsValidRoute-pt-BR) | [Русский](A3D_IsValidRoute-ru)

Si existe una ruta.

```pawn
native bool:A3D_IsValidRoute(Route:routeid);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `Route:routeid` | Ruta que se comprueba. |

## Observaciones

Una ruta es válida desde que se encuentra hasta que se destruye, o hasta que se descarga el script que la encontró. El id de una ruta destruida puede pasar a la siguiente ruta, así que solo vale la pena comprobar un id mientras el script todavía lo guarda.

## Ejemplo

```pawn
stock bool:ShowIfValid(playerid, Route:routeid) {
    if (!A3D_IsValidRoute(routeid)) {
        return false;
    }

    return A3D_ShowRouteForPlayer(playerid, routeid);
}
```

## Relacionado

- [A3D_FindRoute](A3D_FindRoute-es): Encuentra la mejor ruta entre dos puntos por los caminos del juego.
- [A3D_DestroyRoute](A3D_DestroyRoute-es): Destruye una ruta y la oculta a los jugadores que la ven.
