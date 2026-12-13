**English** | [Español](A3D_IsValidDiscTable-es) | [Português](A3D_IsValidDiscTable-pt-BR) | [Русский](A3D_IsValidDiscTable-ru)

Whether a table of discs exists.

```pawn
native bool:A3D_IsValidDiscTable(DiscTable:tableid);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `DiscTable:tableid` | The table. |

## Returns

- `true` when the table exists.
- `false` when the table does not exist.

## Example

Makes the table the first time it is needed.

```pawn
static
    DiscTable:gTable = INVALID_DISC_TABLE_ID
;

stock DiscTable:GetGameTable() {
    if (!A3D_IsValidDiscTable(gTable)) {
        gTable = A3D_CreateDiscTable();
    }
    return gTable;
}
```

## Related

- [A3D_CreateDiscTable](A3D_CreateDiscTable): Create a table of discs: circles that slide on a plane and knock each other, the walls and the pockets of the table, as pool balls seen from above, pucks or curling stones.
- [A3D_DestroyDiscTable](A3D_DestroyDiscTable): Destroy a table of discs with its walls, pockets, discs and steps.
