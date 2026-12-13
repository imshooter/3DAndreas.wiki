**English** | [Español](A3D_RemoveExtra-es) | [Português](A3D_RemoveExtra-pt-BR) | [Русский](A3D_RemoveExtra-ru)

Forget a number kept on a physics object: a key goes, and a slot from `0` to `7` goes back to `0`.

```pawn
native bool:A3D_RemoveExtra(Physic:physicid, slot);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `Physic:physicid` | Physics object to change. |
| `slot` | Slot of the number, from `0` to `7`, or an `A3D_EXTRA_KEY`. |

## Returns

- `true` when it was forgotten.
- `false` when `physicid` is not a physics object, or it kept no such key.

## Remarks

Destroying the object forgets every number it keeps, so a script removes a key only from an object that lives on, such as a crate handed from one job to another.

## Example

Frees a crate from a job without destroying it.

```pawn
#define JOB_KEY A3D_EXTRA_KEY(0x6A6F62)

stock ReleaseCrate(Physic:physicid) {
    A3D_RemoveExtra(physicid, JOB_KEY);
}
```

## Related

- [A3D_SetExtra](A3D_SetExtra): Keep a number on a physics object, such as the item it stands for.
- [A3D_HasExtra](A3D_HasExtra): Whether a physics object keeps a number in a slot.
