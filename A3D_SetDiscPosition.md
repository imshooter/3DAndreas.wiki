**English** | [Español](A3D_SetDiscPosition-es) | [Português](A3D_SetDiscPosition-pt-BR) | [Русский](A3D_SetDiscPosition-ru)

Place a disc. A run leaves every disc where it stopped.

```pawn
native bool:A3D_SetDiscPosition(DiscTable:tableid, disc, Float:x, Float:y);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `DiscTable:tableid` | The table. |
| `disc` | The disc. |
| `Float:x` | Its centre, on the X axis of the table. |
| `Float:y` | Its centre, on the Y axis. |

## Returns

- `true` when the disc was placed.
- `false` when the table or the disc does not exist, or a value is not a number.

## Remarks

The place is not checked against the walls or the other discs, so a script that places a disc by hand keeps it clear of them.

## Example

Puts the cue ball where a player placed it, unless another ball lies there.

```pawn
stock bool:PlaceCueBall(DiscTable:tableid, cue, count, Float:x, Float:y, Float:radius) {
    new
        Float:otherX,
        Float:otherY
    ;

    for (new i; i != count; ++i) {
        if (i != cue && A3D_IsDiscOnTable(tableid, i) && A3D_GetDiscPosition(tableid, i, otherX, otherY) && VectorSize(otherX - x, otherY - y, 0.0) < radius * 2.0) {
            return false;
        }
    }
    return A3D_SetDiscPosition(tableid, cue, x, y);
}
```

## Related

- [A3D_GetDiscPosition](A3D_GetDiscPosition): Where a disc is, or where it fell in.
- [A3D_SetDiscOnTable](A3D_SetDiscOnTable): Put a disc back on the table or take it off. A run takes off the discs that fall in a pocket.
