**English** | [Español](A3D_GetWorld-es) | [Português](A3D_GetWorld-pt-BR) | [Русский](A3D_GetWorld-ru)

The virtual world of a physics object.

```pawn
native A3D_GetWorld(Physic:physicid);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `Physic:physicid` | Physics object to read. |

## Returns

- The world, `-1` for every world.
- `-1` when `physicid` is not a physics object.

## Remarks

`-1` is both an object of every world and the answer for an id that is not a physics object. [A3D_IsValidObject](A3D_IsValidObject) tells them apart.

## Related

- [A3D_SetWorld](A3D_SetWorld): Move a physics object, a static object or a zone to another virtual world.
