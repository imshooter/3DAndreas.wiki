**English** | [Español](A3D_CreateDiscTable-es) | [Português](A3D_CreateDiscTable-pt-BR) | [Русский](A3D_CreateDiscTable-ru)

Create a table of discs: circles that slide on a plane and knock each other, the walls and the pockets of the table, as pool balls seen from above, pucks or curling stones.

A table has its own coordinates and is not part of the physics world. A run moves one disc and works out at once every contact until all of them stop, as steps that a script plays back with moves of objects. A moving disc goes in a straight line at one speed until the next step, and every `step` seconds its speed drops by `rolling + damping * speed` times `step`. The discs weigh the same. The table lasts until `A3D_DestroyDiscTable`, or until the script that made it unloads.

```pawn
native DiscTable:A3D_CreateDiscTable(
    Float:rolling = 0.05,
    Float:damping = 0.3,
    Float:stop = 0.01,
    Float:step = 0.1
);
```

## Parameters

| Parameter | Description | Default |
| --- | --- | --- |
| `Float:rolling` | Speed lost every second whatever the speed, in m/s. | `0.05` |
| `Float:damping` | Share of the speed lost every second. | `0.3` |
| `Float:stop` | Speed below which a disc stops, in m/s. | `0.01` |
| `Float:step` | Seconds between two drops of speed. | `0.1` |

## Returns

- The table.
- `INVALID_DISC_TABLE_ID` when a value is negative or not a number, or `step` is not above `0.0`.

## Remarks

With the defaults, a disc set off at 1 m/s slides 2.27 metres and stops after 6.2 seconds. A smaller `step` follows the drop of speed more closely and makes more steps. [Tables of discs](Disc-Tables) tells how a run is played back.

## Example

Makes a table two metres by one with a wall on each side.

```pawn
static
    DiscTable:gTable = INVALID_DISC_TABLE_ID
;

stock CreateGameTable() {
    gTable = A3D_CreateDiscTable(0.05, 0.3);
    A3D_AddDiscWall(gTable, -1.0, -0.5, 1.0, -0.5);
    A3D_AddDiscWall(gTable, -1.0, 0.5, 1.0, 0.5);
    A3D_AddDiscWall(gTable, -1.0, -0.5, -1.0, 0.5);
    A3D_AddDiscWall(gTable, 1.0, -0.5, 1.0, 0.5);
}
```

## Related

- [A3D_DestroyDiscTable](A3D_DestroyDiscTable): Destroy a table of discs with its walls, pockets, discs and steps.
- [A3D_AddDiscWall](A3D_AddDiscWall): Add a wall from one point to another. Discs bounce off both of its sides and off its ends.
- [A3D_AddDisc](A3D_AddDisc): Add a disc on the table.
- [A3D_RunDiscTable](A3D_RunDiscTable): Set a disc moving and work out every step until all discs stop, replacing the steps of the last run.
