**English** | [Español](A3D_GetModelRestRotation-es) | [Português](A3D_GetModelRestRotation-pt-BR) | [Русский](A3D_GetModelRestRotation-ru)

Find how a model, as the game draws it, rests on level ground when it is laid there with a rotation, such as a gun laid on its side lying along its length.

```pawn
native bool:A3D_GetModelRestRotation(
    modelid,
    Float:rx,
    Float:ry,
    Float:rz,
    &Float:restX,
    &Float:restY,
    &Float:restZ
);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `modelid` | Model to lay down, custom models included. |
| `Float:rx` | Rotation it is laid with on the X axis. |
| `Float:ry` | Rotation on the Y axis. |
| `Float:rz` | Rotation on the Z axis. |
| `&Float:restX` | Rotation it rests with on the X axis. |
| `&Float:restY` | Rotation on the Y axis. |
| `&Float:restZ` | Rotation on the Z axis. |

## Returns

- `true` when the rotation was written.
- `false` when the database does not know how the model is drawn, or the rotation is not finite.

## Remarks

A rotation picks the side a model lies on, but no model of the game is drawn quite straight. A gun laid on its side with a quarter turn on the X axis rests on the tip of its barrel, with its stock in the air. This native brings the rotation to rest: of the faces of the convex hull of the drawn model that its centre of mass stands over, the ones it could rest on, the face nearest to its bottom as turned is brought straight down by the smallest rotation. The AK-47 laid that way turns 7 degrees and goes from 13 to 5 centimetres high.

The side the model lies on and the way it faces stay as given, and a model with a flat bottom, such as a box, keeps its rotation. A model that holds no volume, such as a flat sign, keeps the rotation it is given. The rest is for level ground. On a slope, compose it with the tilt of the ground from [A3D_GetSurfaceRotation](A3D_GetSurfaceRotation) through [A3D_GetOffsetRotation](A3D_GetOffsetRotation). It takes 0.5 to 1 microsecond.

## Example

Lays a gun on the ground under a point, along its length.

```pawn
stock LayGun(modelid, Float:x, Float:y, Float:groundZ, Float:angle) {
    new
        Float:rx,
        Float:ry,
        Float:rz,
        Float:minX,
        Float:minY,
        Float:minZ,
        Float:maxX,
        Float:maxY,
        Float:maxZ
    ;

    if (!A3D_GetModelRestRotation(modelid, 90.0, 0.0, angle, rx, ry, rz)) {
        return INVALID_OBJECT_ID;
    }

    A3D_GetModelVisualBox(modelid, minX, minY, minZ, maxX, maxY, maxZ, rx, ry, rz);

    return CreateObject(modelid, x, y, groundZ - minZ, rx, ry, rz);
}
```

## Related

- [A3D_GetModelVisualBox](A3D_GetModelVisualBox): Find the box that holds a model as the game draws it, around its position.
- [A3D_SweepModel](A3D_SweepModel): Move a model, as the game draws it, along a segment and find where it first touches something.
- [A3D_GetSurfaceRotation](A3D_GetSurfaceRotation): Find the rotation that stands an object on a surface.
