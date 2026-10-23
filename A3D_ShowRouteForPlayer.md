Show a route on the radar and the map of a player as a line, which moves on as they go.

The line is made of gang zones sent straight to the client of the player. They are not gang zones of the server, so they take no memory or id there, only room among the 1024 gang zones the client shows. Half of them draw the route ahead of the player without a gap, and the rest mark the way beyond as dots. A player is shown one route at a time. `A3D_OnRouteArrived` and `A3D_OnRouteLeft` tell the script that found the route when the player reaches its end or strays from it.

```pawn
native bool:A3D_ShowRouteForPlayer(
    playerid,
    Route:routeid,
    colour = 0x9966FFFF,
    Float:width = 8.0,
    squares = 128
);
```

## Parameters

| Parameter | Description | Default |
| --- | --- | --- |
| `playerid` | Player to show the route to. |  |
| `Route:routeid` | Route to show. |  |
| `colour` | Colour of the line, as `0xRRGGBBAA`. | `0x9966FFFF` |
| `Float:width` | Width of the line, in metres. | `8.0` |
| `squares` | Most gang zones the line may use, up to `512`. | `128` |

## Returns

- `true` when the route is shown.
- `false` when the player or the route does not exist.

## Remarks

Five times a second the component finds where the player is on the route and moves the line on: the part behind them goes, and more of the way ahead comes. Only the gang zones that change are sent, a few a second at the speed of a car.

The squares are `width` metres wide and stand that far apart along the route ahead, about 500 metres of it with the default 128 squares. Beyond that the rest of the route is marked with bigger squares further apart, so the map of the pause menu shows the whole way.

A player sees one route at a time, from every script. Showing another route hides the first. Gang zones show on the radar and the map, not in the world. Bots are never shown a route.

## Example

Leads a player to the place they mark on the map.

```pawn
public OnPlayerClickMap(playerid, Float:fX, Float:fY, Float:fZ) {
    new
        Float:x,
        Float:y,
        Float:z,
        Route:routeid
    ;

    GetPlayerPos(playerid, x, y, z);
    routeid = A3D_FindRoute(x, y, z, fX, fY, fZ);

    if (routeid != INVALID_ROUTE_ID) {
        A3D_DestroyRoute(A3D_GetPlayerRoute(playerid));
        A3D_ShowRouteForPlayer(playerid, routeid, 0xFFCC00FF);
    }

    return 1;
}
```

## Related

- [A3D_HideRouteForPlayer](A3D_HideRouteForPlayer): Hide the route shown to a player.
- [A3D_GetPlayerRoute](A3D_GetPlayerRoute): The route shown to a player.
- [A3D_OnRouteArrived](A3D_OnRouteArrived): A player reached the end of the route shown to them. The route stays on the map until it is hidden or destroyed.
- [A3D_OnRouteLeft](A3D_OnRouteLeft): A player strayed more than 30 metres from the route shown to them. It is not called again until they come back within 15 metres.
- [A3D_FindRoute](A3D_FindRoute): Find the best route between two points along the paths of the game.
