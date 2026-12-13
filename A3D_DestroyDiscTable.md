**English** | [Español](A3D_DestroyDiscTable-es) | [Português](A3D_DestroyDiscTable-pt-BR) | [Русский](A3D_DestroyDiscTable-ru)

Destroy a table of discs with its walls, pockets, discs and steps.

```pawn
native bool:A3D_DestroyDiscTable(DiscTable:tableid);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `DiscTable:tableid` | The table. |

## Returns

- `true` when the table was destroyed.
- `false` when the table does not exist.

## Remarks

Its id may go to the next table created. The tables of a script are destroyed when it unloads, so a gamemode does not have to destroy its own on a restart.

## Example

Destroys the table of a game that ended.

```pawn
static
    DiscTable:gTable = INVALID_DISC_TABLE_ID
;

stock EndGame() {
    A3D_DestroyDiscTable(gTable);
    gTable = INVALID_DISC_TABLE_ID;
}
```

## Related

- [A3D_CreateDiscTable](A3D_CreateDiscTable): Create a table of discs: circles that slide on a plane and knock each other, the walls and the pockets of the table, as pool balls seen from above, pucks or curling stones.
- [A3D_IsValidDiscTable](A3D_IsValidDiscTable): Whether a table of discs exists.
