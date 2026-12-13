**English** | [Español](A3D_AddDiscPocket-es) | [Português](A3D_AddDiscPocket-pt-BR) | [Русский](A3D_AddDiscPocket-ru)

Add a pocket. A disc whose edge comes within `radius` of its centre falls in and leaves the table.

```pawn
native A3D_AddDiscPocket(DiscTable:tableid, Float:x, Float:y, Float:radius);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `DiscTable:tableid` | The table. |
| `Float:x` | The centre, on the X axis of the table. |
| `Float:y` | The centre, on the Y axis. |
| `Float:radius` | How near the centre the edge of a disc falls in. |

## Returns

- The index of the pocket, counted from `0`.
- `-1` when the table does not exist, a value is not a number or the radius is negative.

## Remarks

A disc that falls in stays where its edge reached the pocket, off the table, and its last step is `A3D_DISC_STEP_POCKET`. [A3D_SetDiscOnTable](A3D_SetDiscOnTable) puts it back.

## Example

Six pockets, at the corners and in the middle of the long sides, for the cushions of [A3D_AddDiscWall](A3D_AddDiscWall).

```pawn
stock AddPockets(DiscTable:tableid, Float:halfLength, Float:halfWidth, Float:radius) {
    for (new i; i != 3; ++i) {
        A3D_AddDiscPocket(tableid, halfLength * float(i - 1), -halfWidth, radius);
        A3D_AddDiscPocket(tableid, halfLength * float(i - 1), halfWidth, radius);
    }
}
```

## Related

- [A3D_AddDiscWall](A3D_AddDiscWall): Add a wall from one point to another. Discs bounce off both of its sides and off its ends.
- [A3D_IsDiscOnTable](A3D_IsDiscOnTable): Whether a disc is on the table.
