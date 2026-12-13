**English** | [Español](A3D_SetRotation-es) | [Português](A3D_SetRotation-pt-BR) | [Русский](A3D_SetRotation-ru)

Turn a physics object to a new rotation at once.

Physics objects resting on it wake up and fall.

```pawn
native bool:A3D_SetRotation(Physic:physicid, Float:rx, Float:ry, Float:rz);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `Physic:physicid` | Physics object to turn. |
| `Float:rx` | Rotation on the X axis. |
| `Float:ry` | Rotation on the Y axis. |
| `Float:rz` | Rotation on the Z axis. |

## Returns

- `true` when it was turned.
- `false` when `physicid` is not a physics object.

## Remarks

The rotation is that of `SetObjectRot`, in degrees. The object turns at once and players see it turned at once. The spin is kept and a moving object wakes up.

## Example

Stands a fallen crate upright again.

```pawn
stock StandUp(Physic:crate) {
    new
        Float:rx,
        Float:ry,
        Float:rz
    ;

    A3D_GetRotation(crate, rx, ry, rz);
    A3D_SetRotation(crate, 0.0, 0.0, rz);
}
```

## Related

- [A3D_GetRotation](A3D_GetRotation): The rotation of a physics object, as an object rotation.
- [A3D_SetPosition](A3D_SetPosition): Move a physics object to a new place at once.
- [A3D_GetSurfaceRotation](A3D_GetSurfaceRotation): Find the rotation that stands an object on a surface, such as a crate on a slope.
