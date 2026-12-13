**English** | [Español](A3D_GetVelocity-es) | [Português](A3D_GetVelocity-pt-BR) | [Русский](A3D_GetVelocity-ru)

The velocity of a moving physics object.

```pawn
native bool:A3D_GetVelocity(Physic:physicid, &Float:vx, &Float:vy, &Float:vz);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `Physic:physicid` | Physics object to read. |
| `&Float:vx` | Velocity on the X axis, in metres per second. |
| `&Float:vy` | Velocity on the Y axis, in metres per second. |
| `&Float:vz` | Velocity on the Z axis, in metres per second. |

## Returns

- `true` when the velocity was written.
- `false` when `physicid` is not a moving physics object.

## Remarks

The velocity is that of the centre of mass. An object at rest gives zeros.

## Example

```pawn
stock bool:IsFalling(Physic:physicid) {
    new
        Float:vx,
        Float:vy,
        Float:vz
    ;

    if (!A3D_GetVelocity(physicid, vx, vy, vz)) {
        return false;
    }

    return vz < -1.0;
}
```

## Related

- [A3D_SetVelocity](A3D_SetVelocity): Set the velocity of a moving physics object and wake it up.
- [A3D_GetSpeed](A3D_GetSpeed): The speed of a moving physics object.
- [A3D_GetMoveAngle](A3D_GetMoveAngle): The direction a moving physics object travels on the ground, as a facing angle.
