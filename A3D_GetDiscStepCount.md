**English** | [Español](A3D_GetDiscStepCount-es) | [Português](A3D_GetDiscStepCount-pt-BR) | [Русский](A3D_GetDiscStepCount-ru)

The number of steps of the last run.

```pawn
native A3D_GetDiscStepCount(DiscTable:tableid);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `DiscTable:tableid` | The table. |

## Returns

- The number of steps.
- `0` when there was no run, or the table does not exist.

## Example

Finds the disc the cue knocked first, as the rules of pool ask.

```pawn
stock GetFirstKnocked(DiscTable:tableid, cue) {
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
        if (disc == cue && kind == A3D_DISC_STEP_DISC) {
            return other;
        }
    }
    return -1;
}
```

## Related

- [A3D_GetDiscStep](A3D_GetDiscStep): A step of the last run.
- [A3D_RunDiscTable](A3D_RunDiscTable): Set a disc moving and work out every step until all discs stop, replacing the steps of the last run.
