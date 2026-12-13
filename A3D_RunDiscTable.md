**English** | [Español](A3D_RunDiscTable-es) | [Português](A3D_RunDiscTable-pt-BR) | [Русский](A3D_RunDiscTable-ru)

Set a disc moving and work out every step until all discs stop, replacing the steps of the last run.

Steps come in the order of their time. Each disc that moves has a first step where it starts and one more wherever its speed changes: a drop of speed, a knock, a wall or a pocket. Contacts are exact between drops of speed.

```pawn
native A3D_RunDiscTable(
    DiscTable:tableid,
    disc,
    Float:velocityX,
    Float:velocityY,
    Float:limit = 20.0,
    steps = 4096
);
```

## Parameters

| Parameter | Description | Default |
| --- | --- | --- |
| `DiscTable:tableid` | The table. | |
| `disc` | The disc set moving. | |
| `Float:velocityX` | Its speed on the X axis, in m/s. | |
| `Float:velocityY` | Its speed on the Y axis, in m/s. | |
| `Float:limit` | Seconds after which every disc is stopped. | `20.0` |
| `steps` | Most steps kept. The run stops every disc when it nears them. | `4096` |

## Returns

- The number of steps.
- `0` when the table or the disc does not exist, the disc is off the table, a value is not a number, `limit` is not above `0.0` or `steps` is under four for each disc.

## Remarks

The run is worked out at once, in the native. Measured on one computer, a break of sixteen discs on a table with six walls and six pockets makes 837 steps in 0.38 ms. A run starts from where the last one left the discs. [Tables of discs](Disc-Tables) tells how its steps are played back.

## Example

Strikes the cue ball towards an angle on the table.

```pawn
stock StrikeCueBall(DiscTable:tableid, cue, Float:angle, Float:speed) {
    return A3D_RunDiscTable(tableid, cue, speed * floatcos(angle, degrees), speed * floatsin(angle, degrees));
}
```

## Related

- [A3D_GetDiscStepCount](A3D_GetDiscStepCount): The number of steps of the last run.
- [A3D_GetDiscStep](A3D_GetDiscStep): A step of the last run.
- [A3D_CreateDiscTable](A3D_CreateDiscTable): Create a table of discs: circles that slide on a plane and knock each other, the walls and the pockets of the table, as pool balls seen from above, pucks or curling stones.
