**English** | [Español](A3D_GetPlayerRoute-es) | [Português](A3D_GetPlayerRoute-pt-BR) | [Русский](A3D_GetPlayerRoute-ru)

The route shown to a player.

```pawn
native Route:A3D_GetPlayerRoute(playerid);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `playerid` | Player to check. |

## Returns

- The route.
- `INVALID_ROUTE_ID` when no route is shown to the player.

## Remarks

The route may belong to another script. A route stays shown after the player arrives, until a script hides or destroys it.

## Example

```pawn
stock bool:IsFollowingRoute(playerid) {
    return A3D_GetPlayerRoute(playerid) != INVALID_ROUTE_ID;
}
```

## Related

- [A3D_ShowRouteForPlayer](A3D_ShowRouteForPlayer): Show a route on the radar and the map of a player as a line, which moves on as they go.
- [A3D_HideRouteForPlayer](A3D_HideRouteForPlayer): Hide the route shown to a player.
