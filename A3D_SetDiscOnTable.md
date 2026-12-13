**English** | [Español](A3D_SetDiscOnTable-es) | [Português](A3D_SetDiscOnTable-pt-BR) | [Русский](A3D_SetDiscOnTable-ru)

Put a disc back on the table or take it off. A run takes off the discs that fall in a pocket.

```pawn
native bool:A3D_SetDiscOnTable(DiscTable:tableid, disc, bool:onTable);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `DiscTable:tableid` | The table. |
| `disc` | The disc. |
| `bool:onTable` | Whether it is on the table. |

## Returns

- `true` when the disc exists.
- `false` when the table or the disc does not exist.

## Remarks

A disc off the table does not move in a run, and the other discs pass through it.

## Example

Puts the cue ball back on its spot after it fell in.

```pawn
stock RespotCueBall(DiscTable:tableid, cue) {
    if (!A3D_IsDiscOnTable(tableid, cue)) {
        A3D_SetDiscOnTable(tableid, cue, true);
        A3D_SetDiscPosition(tableid, cue, -0.5, 0.0);
    }
}
```

## Related

- [A3D_IsDiscOnTable](A3D_IsDiscOnTable): Whether a disc is on the table.
- [A3D_AddDiscPocket](A3D_AddDiscPocket): Add a pocket. A disc whose edge comes within `radius` of its centre falls in and leaves the table.
