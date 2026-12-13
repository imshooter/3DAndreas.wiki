**English** | [Español](A3D_AddDisc-es) | [Português](A3D_AddDisc-pt-BR) | [Русский](A3D_AddDisc-ru)

Add a disc on the table.

```pawn
native A3D_AddDisc(DiscTable:tableid, Float:x, Float:y, Float:radius, Float:bounce = 0.95);
```

## Parameters

| Parameter | Description | Default |
| --- | --- | --- |
| `DiscTable:tableid` | The table. | |
| `Float:x` | Its centre, on the X axis of the table. | |
| `Float:y` | Its centre, on the Y axis. | |
| `Float:radius` | Its radius. | |
| `Float:bounce` | Share of the speed of a knock that comes back, averaged with the other disc's. | `0.95` |

## Returns

- The index of the disc, counted from `0`.
- `-1` when the table does not exist, a value is not a number or the radius is not above `0.0`.

## Remarks

Discs are numbered in the order they are added and keep their number for the life of the table. Two discs that knock share their speed along the line between their centres, as two balls of the same weight do.

## Example

Racks fifteen balls in a triangle with its point at `x`, a millimetre apart.

```pawn
stock AddRack(DiscTable:tableid, Float:x, Float:y, Float:radius) {
    new const
        Float:apart = radius * 2.0 + 0.001
    ;

    for (new i; i != 5; ++i) {
        for (new j; j <= i; ++j) {
            A3D_AddDisc(tableid, x + apart * 0.8661 * float(i), y + apart * 0.5 * float(2 * j - i), radius);
        }
    }
}
```

## Related

- [A3D_SetDiscPosition](A3D_SetDiscPosition): Place a disc. A run leaves every disc where it stopped.
- [A3D_RunDiscTable](A3D_RunDiscTable): Set a disc moving and work out every step until all discs stop, replacing the steps of the last run.
