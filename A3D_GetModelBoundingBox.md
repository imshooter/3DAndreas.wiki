**English** | [Español](A3D_GetModelBoundingBox-es) | [Português](A3D_GetModelBoundingBox-pt-BR) | [Русский](A3D_GetModelBoundingBox-ru)

Find the box that holds a model, around its position.

Models without collision, such as plants, still have the box the game gives them.

```pawn
native bool:A3D_GetModelBoundingBox(
    modelid,
    &Float:minX,
    &Float:minY,
    &Float:minZ,
    &Float:maxX,
    &Float:maxY,
    &Float:maxZ,
    Float:rx = 0.0,
    Float:ry = 0.0,
    Float:rz = 0.0
);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `modelid` | Model to read. |
| `&Float:minX` | Lowest corner on the X axis. |
| `&Float:minY` | Lowest corner on the Y axis. |
| `&Float:minZ` | Lowest corner on the Z axis. |
| `&Float:maxX` | Highest corner on the X axis. |
| `&Float:maxY` | Highest corner on the Y axis. |
| `&Float:maxZ` | Highest corner on the Z axis. |
| `Float:rx` | Rotation of the model on the X axis. Defaults to `0.0`. |
| `Float:ry` | Rotation of the model on the Y axis. Defaults to `0.0`. |
| `Float:rz` | Rotation of the model on the Z axis. Defaults to `0.0`. |

## Returns

- `true` when the box was written.
- `false` when the database does not know the model, or the rotation is not finite.

## Remarks

The corners are offsets from the origin of the model, as if it stood at `0.0`, `0.0`, `0.0`. With a rotation, it is the box that holds that box turned, the space the model takes as an object placed with that rotation. `minZ` is how far the model reaches under its origin, which is what a script needs to rest it on the ground.

The database knows every model of the game and the models SA-MP adds. Models with no collision, such as most plants, still have the box the game gives them.

## Example

Stacks a model on top of another of the same kind.

```pawn
stock StackModel(modelid, Float:x, Float:y, Float:z) {
    new
        Float:minX,
        Float:minY,
        Float:minZ,
        Float:maxX,
        Float:maxY,
        Float:maxZ
    ;

    if (!A3D_GetModelBoundingBox(modelid, minX, minY, minZ, maxX, maxY, maxZ)) {
        return INVALID_OBJECT_ID;
    }

    return CreateObject(modelid, x, y, z + maxZ - minZ, 0.0, 0.0, 0.0);
}
```

## Related

- [A3D_GetModelBoundingSphere](A3D_GetModelBoundingSphere): Find the sphere that holds a model, around its position.
- [A3D_CreateBox](A3D_CreateBox): Create a moving physics object shaped like a box.
- [A3D_FindGround](A3D_FindGround): Find the ground under a point.
