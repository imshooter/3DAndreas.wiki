**English** | [Español](A3D_HideRouteForPlayer-es) | [Português](A3D_HideRouteForPlayer-pt-BR) | [Русский](A3D_HideRouteForPlayer-ru)

Hide the route shown to a player.

```pawn
native bool:A3D_HideRouteForPlayer(playerid);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `playerid` | Player to hide it from. |

## Returns

- `true` when the route was hidden.
- `false` when no route is shown to the player.

## Remarks

The route itself is kept and can be shown again. Destroying a route hides it from everyone it is shown to.

## Example

```pawn
public OnPlayerCommandText(playerid, cmdtext[]) {
    if (strcmp(cmdtext, "/hideroute", true) == 0) {
        A3D_HideRouteForPlayer(playerid);

        return 1;
    }

    return 0;
}
```

## Related

- [A3D_ShowRouteForPlayer](A3D_ShowRouteForPlayer): Show a route on the radar and the map of a player as a line, which moves on as they go.
- [A3D_DestroyRoute](A3D_DestroyRoute): Destroy a route, and hide it from the players it is shown to.
