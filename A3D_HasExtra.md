**English** | [Español](A3D_HasExtra-es) | [Português](A3D_HasExtra-pt-BR) | [Русский](A3D_HasExtra-ru)

Whether a physics object keeps a number in a slot: always for the slots `0` to `7`, and for a key once it was set.

```pawn
native bool:A3D_HasExtra(Physic:physicid, slot);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `Physic:physicid` | Physics object to read. |
| `slot` | Slot of the number, from `0` to `7`, or an `A3D_EXTRA_KEY`. |

## Returns

- `true` when the object keeps a number there.
- `false` when it keeps none, or `physicid` is not a physics object.

## Remarks

[A3D_GetExtra](A3D_GetExtra) reads `0` for a key that was never set, so a library asks this first when `0` is a value it keeps, such as the first id of its records. Every physics object passes through the same callbacks, and the keys tell which ones a library made.

## Example

Finds the crate a ray hit, if it hit one.

```pawn
#define CRATE_KEY A3D_EXTRA_KEY(0x637274)

stock GetPhysicCrate(Physic:physicid) {
    if (!A3D_HasExtra(physicid, CRATE_KEY)) {
        return -1;
    }

    return A3D_GetExtra(physicid, CRATE_KEY);
}
```

## Related

- [A3D_SetExtra](A3D_SetExtra): Keep a number on a physics object, such as the item it stands for.
- [A3D_GetExtra](A3D_GetExtra): Read a number kept on a physics object with `A3D_SetExtra`.
- [A3D_RemoveExtra](A3D_RemoveExtra): Forget a number kept on a physics object.
