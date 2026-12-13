**English** | [Español](A3D_GetInterior-es) | [Português](A3D_GetInterior-pt-BR) | [Русский](A3D_GetInterior-ru)

The interior of a physics object.

```pawn
native A3D_GetInterior(Physic:physicid);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `Physic:physicid` | Physics object to read. |

## Returns

- The interior, `-1` for every interior.
- `-1` when `physicid` is not a physics object.

## Remarks

`-1` is both an object of every interior and the answer for an id that is not a physics object. [A3D_IsValidObject](A3D_IsValidObject) tells them apart.

## Related

- [A3D_SetInterior](A3D_SetInterior): Move a physics object, a static object or a zone to another interior. A streamer object shown with it keeps its own interior.
- [A3D_GetWorld](A3D_GetWorld): The virtual world of a physics object.
