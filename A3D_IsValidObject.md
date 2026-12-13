**English** | [Español](A3D_IsValidObject-es) | [Português](A3D_IsValidObject-pt-BR) | [Русский](A3D_IsValidObject-ru)

Whether a physics object, a static object or a zone exists.

```pawn
native bool:A3D_IsValidObject(Physic:physicid);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `Physic:physicid` | Physics object to check. |

## Returns

- `true` when it exists.
- `false` when it does not.

## Remarks

Ids are reused, so a valid id may belong to a newer object than the one a script kept long ago. Keep ids in variables that are reset on destroy, or mark objects with [A3D_SetExtra](A3D_SetExtra).

## Example

```pawn
stock bool:IsBallInPlay(Physic:ball) {
    if (!A3D_IsValidObject(ball)) {
        return false;
    }

    return A3D_IsMoving(ball);
}
```

## Related

- [A3D_DestroyObject](A3D_DestroyObject): Destroy a physics object, a static object or a zone, and the global object that shows it.
- [A3D_SetExtra](A3D_SetExtra): Keep a number on a physics object, such as the item it stands for.
