**English** | [Español](A3D_GetRouteTurnCount-es) | [Português](A3D_GetRouteTurnCount-pt-BR) | [Русский](A3D_GetRouteTurnCount-ru)

Number of turns of a route.

```pawn
native A3D_GetRouteTurnCount(Route:routeid);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `Route:routeid` | Route to read. |

## Returns

- The number of turns.
- `0` when the route does not exist.

## Remarks

Only the turns at junctions count, where a driver chooses a way. A road that bends between junctions makes no turn. A route of a few kilometres has about ten.

## Example

```pawn
stock PrintTurns(Route:routeid) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:distance,
        A3D_TURN:turn
    ;

    for (new index, count = A3D_GetRouteTurnCount(routeid); index != count; ++index) {
        turn = A3D_GetRouteTurn(routeid, index, x, y, z, distance);
        printf("after %.0f metres, turn %i", distance, _:turn);
    }
}
```

## Related

- [A3D_GetRouteTurn](A3D_GetRouteTurn): Read a turn of a route, at a junction where more than two ways meet.
- [A3D_GetRouteProgress](A3D_GetRouteProgress): Find where a point is along a route: the distance left, the distance from the route and the next turn.
