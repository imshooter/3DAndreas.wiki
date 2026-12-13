**English** | [Español](A3D_IsMoving-es) | [Português](A3D_IsMoving-pt-BR) | [Русский](A3D_IsMoving-ru)

Whether a moving physics object is awake, or a static object or zone is on the way of `A3D_MoveObject`.

```pawn
native bool:A3D_IsMoving(Physic:physicid);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `Physic:physicid` | Physics object to check. |

## Returns

- `true` when it moves.
- `false` when it rests, or `physicid` is not a moving physics object.

## Remarks

An object falls asleep when it has moved less than about three centimetres a second for half a second. A sleeping object costs nothing to simulate and sends nothing to players. [A3D_OnStopped](A3D_OnStopped) is called when it falls asleep.

A push, a new velocity, a hit by something awake or the removal of what it rests on wakes it again.

## Example

Waits for every ball of a table to stop before the next shot.

```pawn
static
    Physic:gBalls[16]
;

stock bool:AreBallsResting() {
    for (new i; i != sizeof (gBalls); ++i) {
        if (A3D_IsMoving(gBalls[i])) {
            return false;
        }
    }

    return true;
}
```

## Related

- [A3D_OnStopped](A3D_OnStopped): A moving physics object came to rest, or fell below `3dandreas.floor` and was stopped there.
- [A3D_GetSpeed](A3D_GetSpeed): The speed of a moving physics object.
