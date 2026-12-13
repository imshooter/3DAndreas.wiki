**English** | [Español](A3D_GetPosition-es) | [Português](A3D_GetPosition-pt-BR) | [Русский](A3D_GetPosition-ru)

The position of a physics object.

```pawn
native bool:A3D_GetPosition(Physic:physicid, &Float:x, &Float:y, &Float:z);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `Physic:physicid` | Physics object to read. |
| `&Float:x` | Position on the X axis. |
| `&Float:y` | Position on the Y axis. |
| `&Float:z` | Position on the Z axis. |

## Returns

- `true` when the position was written.
- `false` when `physicid` is not a physics object.

## Remarks

The position of a sphere or a box is its centre. The position of an object shaped like a model is the origin of the model, the same place an object of that model would be created at.

## Example

```pawn
stock Float:GetObjectDistance(playerid, Physic:physicid) {
    new
        Float:x,
        Float:y,
        Float:z
    ;

    if (!A3D_GetPosition(physicid, x, y, z)) {
        return -1.0;
    }

    return GetPlayerDistanceFromPoint(playerid, x, y, z);
}
```

## Related

- [A3D_SetPosition](A3D_SetPosition): Move a physics object to a new place at once.
- [A3D_GetRotation](A3D_GetRotation): The rotation of a physics object, as an object rotation.
- [A3D_GetVelocity](A3D_GetVelocity): The velocity of a moving physics object.
