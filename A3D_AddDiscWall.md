**English** | [Español](A3D_AddDiscWall-es) | [Português](A3D_AddDiscWall-pt-BR) | [Русский](A3D_AddDiscWall-ru)

Add a wall from one point to another. Discs bounce off both of its sides and off its ends.

```pawn
native A3D_AddDiscWall(
    DiscTable:tableid,
    Float:fromX,
    Float:fromY,
    Float:toX,
    Float:toY,
    Float:bounce = 0.8,
    Float:keep = 0.95
);
```

## Parameters

| Parameter | Description | Default |
| --- | --- | --- |
| `DiscTable:tableid` | The table. | |
| `Float:fromX` | One end, on the X axis of the table. | |
| `Float:fromY` | One end, on the Y axis. | |
| `Float:toX` | The other end, on the X axis. | |
| `Float:toY` | The other end, on the Y axis. | |
| `Float:bounce` | Share of the speed into the wall that comes back. | `0.8` |
| `Float:keep` | Share of the speed along the wall that is kept. | `0.95` |

## Returns

- The index of the wall, counted from `0`.
- `-1` when the table does not exist or a value is not a number.

## Remarks

A wall has no thickness, so a disc meets it with its edge from either side. Its ends are round corners, as the noses of the cushions beside the pockets of a pool table.

## Example

Six cushions around a table, with gaps at the corners and in the middle of the long sides for the pockets.

```pawn
stock AddCushions(DiscTable:tableid, Float:halfLength, Float:halfWidth, Float:gap) {
    A3D_AddDiscWall(tableid, -halfLength + gap, -halfWidth, -gap, -halfWidth);
    A3D_AddDiscWall(tableid, gap, -halfWidth, halfLength - gap, -halfWidth);
    A3D_AddDiscWall(tableid, -halfLength + gap, halfWidth, -gap, halfWidth);
    A3D_AddDiscWall(tableid, gap, halfWidth, halfLength - gap, halfWidth);
    A3D_AddDiscWall(tableid, -halfLength, -halfWidth + gap, -halfLength, halfWidth - gap);
    A3D_AddDiscWall(tableid, halfLength, -halfWidth + gap, halfLength, halfWidth - gap);
}
```

## Related

- [A3D_AddDiscPocket](A3D_AddDiscPocket): Add a pocket. A disc whose edge comes within `radius` of its centre falls in and leaves the table.
- [A3D_CreateDiscTable](A3D_CreateDiscTable): Create a table of discs: circles that slide on a plane and knock each other, the walls and the pockets of the table, as pool balls seen from above, pucks or curling stones.
