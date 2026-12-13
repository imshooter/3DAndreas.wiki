**English** | [Español](A3D_GetExtra-es) | [Português](A3D_GetExtra-pt-BR) | [Русский](A3D_GetExtra-ru)

Read a number kept on a physics object with `A3D_SetExtra`.

```pawn
native A3D_GetExtra(Physic:physicid, slot);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `Physic:physicid` | Physics object to read. |
| `slot` | Slot of the number, from `0` to `7`, or an `A3D_EXTRA_KEY`. |

## Returns

- The number, `0` when none was kept.
- `0` when `physicid` is not a physics object, or `slot` is out of range.

## Remarks

`0` is both a number kept and the answer for an id that is not a physics object. Keep `0` out of the values that mean something, or check the id with [A3D_IsValidObject](A3D_IsValidObject).

## Related

- [A3D_SetExtra](A3D_SetExtra): Keep a number on a physics object, such as the item it stands for.
