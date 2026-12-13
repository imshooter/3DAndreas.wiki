**English** | [Español](A3D_GetDiscStep-es) | [Português](A3D_GetDiscStep-pt-BR) | [Русский](A3D_GetDiscStep-ru)

A step of the last run.

```pawn
native bool:A3D_GetDiscStep(
    DiscTable:tableid,
    step,
    &disc,
    &A3D_DISC_STEP:kind,
    &time,
    &Float:x,
    &Float:y,
    &next,
    &other,
    &Float:speed
);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `DiscTable:tableid` | The table. |
| `step` | The step, counted from `0`. |
| `&disc` | Disc of the step. |
| `&A3D_DISC_STEP:kind` | What happened. |
| `&time` | Milliseconds after the start of the run. |
| `&Float:x` | Where the disc is, on the X axis. |
| `&Float:y` | Where the disc is, on the Y axis. |
| `&next` | The next step of the same disc, which it reaches in a straight line at one speed, or `-1` when it stops here. |
| `&other` | The other disc of a knock, the wall or the pocket, or `-1`. |
| `&Float:speed` | Speed of a knock or into a wall, in m/s. |

## Returns

- `true` when the step exists.
- `false` when the table or the step does not exist.

## Remarks

The steps of a disc are linked through `next`, so the whole way of a disc reads from its first step. [Tables of discs](Disc-Tables#steps) tells what each kind holds in `other` and `speed`. `speed` tells how hard a knock or a wall was, as for the sound it makes.

## Example

Prints the steps of the last run.

```pawn
static const gStepNames[A3D_DISC_STEP][] = {
    "move",
    "knock",
    "wall",
    "pocket"
};

stock PrintDiscSteps(DiscTable:tableid) {
    new
        count = A3D_GetDiscStepCount(tableid),
        disc,
        A3D_DISC_STEP:kind,
        time,
        Float:x,
        Float:y,
        next,
        other,
        Float:speed
    ;

    for (new i; i != count; ++i) {
        A3D_GetDiscStep(tableid, i, disc, kind, time, x, y, next, other, speed);
        printf("%5i ms  disc %i  %s at %.3f, %.3f", time, disc, gStepNames[kind], x, y);
    }
}
```

## Related

- [A3D_GetDiscStepCount](A3D_GetDiscStepCount): The number of steps of the last run.
- [A3D_RunDiscTable](A3D_RunDiscTable): Set a disc moving and work out every step until all discs stop, replacing the steps of the last run.
