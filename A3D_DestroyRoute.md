**English** | [Español](A3D_DestroyRoute-es) | [Português](A3D_DestroyRoute-pt-BR) | [Русский](A3D_DestroyRoute-ru)

Destroy a route, and hide it from the players it is shown to.

```pawn
native bool:A3D_DestroyRoute(Route:routeid);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `Route:routeid` | Route to destroy. |

## Returns

- `true` when the route was destroyed.
- `false` when the route does not exist.

## Remarks

The players the route is shown to stop seeing it, and its id may go to the next route found. A script that keeps the ids of its routes should set them back to `INVALID_ROUTE_ID` when it destroys them. The routes of a script are destroyed when it unloads.

## Example

Forgets the route of a player who leaves.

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

## Related

- [A3D_FindRoute](A3D_FindRoute): Find the best route between two points along the paths of the game.
- [A3D_IsValidRoute](A3D_IsValidRoute): Whether a route exists.
- [A3D_HideRouteForPlayer](A3D_HideRouteForPlayer): Hide the route shown to a player.
