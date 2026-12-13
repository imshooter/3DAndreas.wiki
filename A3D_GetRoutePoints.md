**English** | [Español](A3D_GetRoutePoints-es) | [Português](A3D_GetRoutePoints-pt-BR) | [Русский](A3D_GetRoutePoints-ru)

Copy points of a route into three arrays.

```pawn
native A3D_GetRoutePoints(
    Route:routeid,
    Float:x[],
    Float:y[],
    Float:z[],
    start = 0,
    size = sizeof (x)
);
```

## Parameters

| Parameter | Description | Default |
| --- | --- | --- |
| `Route:routeid` | Route to read. |  |
| `Float:x[]` | Points on the X axis. |  |
| `Float:y[]` | Points on the Y axis. |  |
| `Float:z[]` | Points on the Z axis. |  |
| `start` | Index of the first point to copy. | `0` |
| `size` | Room in each array. | `sizeof (x)` |

## Returns

- The number of points copied.

## Remarks

One call copies as many points as fit, which is faster than a call for each point of a long route. `start` and `size` copy a route in parts.

## Example

Lines a route with traffic cones.

```pawn
stock LineWithCones(Route:routeid) {
    new
        Float:x[256],
        Float:y[256],
        Float:z[256],
        count = A3D_GetRoutePoints(routeid, x, y, z)
    ;

    for (new index; index < count; index += 8) {
        CreateObject(1238, x[index], y[index], z[index], 0.0, 0.0, 0.0);
    }
}
```

## Related

- [A3D_GetRoutePoint](A3D_GetRoutePoint): Read a point of a route.
- [A3D_GetRoutePointCount](A3D_GetRoutePointCount): Number of points of a route, from its start to its end.
