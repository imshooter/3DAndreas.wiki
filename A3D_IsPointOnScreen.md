**English** | [Español](A3D_IsPointOnScreen-es) | [Português](A3D_IsPointOnScreen-pt-BR) | [Русский](A3D_IsPointOnScreen-ru)

Whether a point shows on the screen of a player.

```pawn
native bool:A3D_IsPointOnScreen(playerid, Float:x, Float:y, Float:z, bool:sight = false);
```

## Parameters

| Parameter | Description | Default |
| --- | --- | --- |
| `playerid` | Player whose screen it is. |  |
| `Float:x` | Point on the X axis. |  |
| `Float:y` | Point on the Y axis. |  |
| `Float:z` | Point on the Z axis. |  |
| `bool:sight` | Whether the camera must see it, with the map and static objects in the way. | `false` |

## Returns

- `true` when the point shows.
- `false` when it does not, or the player sent no camera yet.

## Remarks

The point shows when it lies in front of the camera and inside the 640 by 448 units of the screen. With `sight`, the line from the camera to the point must also be free of the map and of static objects, in the virtual world of the player.

## Example

Rewards a player who spots a hidden package.

```pawn
stock CheckPackage(playerid, Float:x, Float:y, Float:z) {
    if (GetPlayerDistanceFromPoint(playerid, x, y, z) > 30.0) {
        return;
    }

    if (!A3D_IsPointOnScreen(playerid, x, y, z, true)) {
        return;
    }

    SendClientMessage(playerid, -1, "You spotted a package.");
}
```

## Related

- [A3D_WorldToScreen](A3D_WorldToScreen): Find where a point of the world shows on the screen of a player.
- [A3D_IsLineOfSight](A3D_IsLineOfSight): Whether nothing stands between two points.
