**English** | [Español](A3D_IsDiscOnTable-es) | [Português](A3D_IsDiscOnTable-pt-BR) | [Русский](A3D_IsDiscOnTable-ru)

Whether a disc is on the table.

```pawn
native bool:A3D_IsDiscOnTable(DiscTable:tableid, disc);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `DiscTable:tableid` | The table. |
| `disc` | The disc. |

## Returns

- `true` when the disc is on the table.
- `false` when it is off the table, or the table or the disc does not exist.

## Example

Counts the discs still on the table.

```pawn
stock CountDiscsLeft(DiscTable:tableid, count) {
    new
        left
    ;

    for (new i; i != count; ++i) {
        if (A3D_IsDiscOnTable(tableid, i)) {
            ++left;
        }
    }
    return left;
}
```

## Related

- [A3D_SetDiscOnTable](A3D_SetDiscOnTable): Put a disc back on the table or take it off. A run takes off the discs that fall in a pocket.
- [A3D_AddDiscPocket](A3D_AddDiscPocket): Add a pocket. A disc whose edge comes within `radius` of its centre falls in and leaves the table.
