**English** | [Español](A3D_GetDiscPosition-es) | [Português](A3D_GetDiscPosition-pt-BR) | [Русский](A3D_GetDiscPosition-ru)

Where a disc is, or where it fell in.

```pawn
native bool:A3D_GetDiscPosition(DiscTable:tableid, disc, &Float:x, &Float:y);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `DiscTable:tableid` | The table. |
| `disc` | The disc. |
| `&Float:x` | Its centre, on the X axis of the table. |
| `&Float:y` | Its centre, on the Y axis. |

## Returns

- `true` when the disc exists.
- `false` when the table or the disc does not exist.

## Example

Puts the object of a disc where the disc is, on a table whose centre is at `tableX`, `tableY` in the world.

```pawn
stock ShowDisc(objectid, DiscTable:tableid, disc, Float:tableX, Float:tableY, Float:z) {
    new
        Float:x,
        Float:y
    ;

    if (A3D_GetDiscPosition(tableid, disc, x, y)) {
        SetObjectPos(objectid, tableX + x, tableY + y, z);
    }
}
```

## Related

- [A3D_SetDiscPosition](A3D_SetDiscPosition): Place a disc. A run leaves every disc where it stopped.
- [A3D_GetDiscStep](A3D_GetDiscStep): A step of the last run.
