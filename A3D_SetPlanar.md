**English** | [Español](A3D_SetPlanar-es) | [Português](A3D_SetPlanar-pt-BR) | [Русский](A3D_SetPlanar-ru)

Keep a moving physics object at its height, so it only moves along the ground.

```pawn
native bool:A3D_SetPlanar(Physic:physicid, bool:planar = true);
```

## Parameters

| Parameter | Description | Default |
| --- | --- | --- |
| `Physic:physicid` | Physics object to change. |  |
| `bool:planar` | `true` to keep its height, `false` to let it move freely again. | `true` |

## Returns

- `true` when it was changed.
- `false` when `physicid` is not a moving physics object.

## Remarks

A planar object never moves up or down. Gravity and every push along the Z axis are ignored while it is planar, so it slides and rolls on the plane where it was. It still turns freely.

It keeps balls on a table that must never jump, or objects of a game played on a flat floor.

## Example

A block for a table game that slides on ice.

```pawn
stock Physic:CreateSlidingBlock(modelid, Float:x, Float:y, Float:z) {
    new const
        Physic:block = A3D_CreateBox(modelid, 0.1, 0.1, 0.04, x, y, z, 0.0, 0.0, 0.0, 0.2)
    ;

    A3D_SetPlanar(block);
    A3D_SetFriction(block, 0.05);

    return block;
}
```

## Related

- [A3D_SetRollingFriction](A3D_SetRollingFriction): Slow a moving physics object down by a constant amount, as a ball rolling on cloth.
- [A3D_SetGravity](A3D_SetGravity): Set how strongly a moving physics object falls.
