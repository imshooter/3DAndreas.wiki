**English** | [Español](A3D_IsValidRoute-es) | [Português](A3D_IsValidRoute-pt-BR) | [Русский](A3D_IsValidRoute-ru)

Whether a route exists.

```pawn
native bool:A3D_IsValidRoute(Route:routeid);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `Route:routeid` | Route to check. |

## Remarks

A route is valid from the moment it is found until it is destroyed, or until the script that found it unloads. The id of a destroyed route may be given to the next route, so an id is only worth checking while the script still holds it.

## Example

```pawn
stock bool:ShowIfValid(playerid, Route:routeid) {
    if (!A3D_IsValidRoute(routeid)) {
        return false;
    }

    return A3D_ShowRouteForPlayer(playerid, routeid);
}
```

## Related

- [A3D_FindRoute](A3D_FindRoute): Find the best route between two points along the paths of the game.
- [A3D_DestroyRoute](A3D_DestroyRoute): Destroy a route, and hide it from the players it is shown to.
