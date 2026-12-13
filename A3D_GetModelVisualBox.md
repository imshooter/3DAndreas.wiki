**English** | [Español](A3D_GetModelVisualBox-es) | [Português](A3D_GetModelVisualBox-pt-BR) | [Русский](A3D_GetModelVisualBox-ru)

Find the box that holds a model as the game draws it, around its position.

The box holds what the model file draws rather than the collision, which can reach well past it, and weapons, which have no collision, have one too.

```pawn
native bool:A3D_GetModelVisualBox(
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
| `modelid` | Model to read, custom models included. |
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
- `false` when the database does not know how the model is drawn, or the rotation is not finite.

## Remarks

The box comes from the convex hull of what the .dff file of the model draws, which `world.db` keeps from version 3 on, without the damaged parts and without the flash of a gun. With a rotation it holds the drawn model turned, tight to it, where [A3D_GetModelBoundingBox](A3D_GetModelBoundingBox) holds the box of the collision turned, which grows at every angle. `minZ` is how far the model reaches under its position, so an object placed `-minZ` above a floor rests on it, standing or lying.

The collision box of a model often reaches past what it draws. Placed by it, a potted palm of the game floats a metre above the ground and the stand of a television sinks out of sight, where placed by this box each stands on the ground. Custom models added with `AddSimpleModel` read their drawing from their own .dff file the first time a native asks for them. A database of an older version holds no drawing of the models of the game, and the native returns `false` for them.

## Example

Lays a weapon on its side on the ground under a point.

```pawn
stock LayWeapon(modelid, Float:x, Float:y, Float:groundZ) {
    new
        Float:minX,
        Float:minY,
        Float:minZ,
        Float:maxX,
        Float:maxY,
        Float:maxZ
    ;

    if (!A3D_GetModelVisualBox(modelid, minX, minY, minZ, maxX, maxY, maxZ, 90.0, 0.0, 0.0)) {
        return INVALID_OBJECT_ID;
    }

    return CreateObject(modelid, x, y, groundZ - minZ, 90.0, 0.0, 0.0);
}
```

## Related

- [A3D_GetModelRestRotation](A3D_GetModelRestRotation): Find how a model, as the game draws it, rests on level ground when it is laid there with a rotation.
- [A3D_SweepModel](A3D_SweepModel): Move a model, as the game draws it, along a segment and find where it first touches something.
- [A3D_GetModelBoundingBox](A3D_GetModelBoundingBox): Find the box that holds a model, around its position.
