**English** | [Español](A3D_GetModelBoundingSphere-es) | [Português](A3D_GetModelBoundingSphere-pt-BR) | [Русский](A3D_GetModelBoundingSphere-ru)

Find the sphere that holds a model, around its position.

```pawn
native bool:A3D_GetModelBoundingSphere(modelid, &Float:x, &Float:y, &Float:z, &Float:radius);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `modelid` | Model to read. |
| `&Float:x` | Centre on the X axis. |
| `&Float:y` | Centre on the Y axis. |
| `&Float:z` | Centre on the Z axis. |
| `&Float:radius` | Radius of the sphere. |

## Returns

- `true` when the sphere was written.
- `false` when the database does not know the model.

## Remarks

The centre is an offset from the origin of the model, as for [A3D_GetModelBoundingBox](A3D_GetModelBoundingBox). The sphere holds the whole model, so for a round model its radius suits [A3D_CreateSphere](A3D_CreateSphere).

## Example

```pawn
stock Physic:CreateModelSphere(modelid, Float:x, Float:y, Float:z, Float:mass) {
    new
        Float:centreX,
        Float:centreY,
        Float:centreZ,
        Float:radius
    ;

    if (!A3D_GetModelBoundingSphere(modelid, centreX, centreY, centreZ, radius)) {
        return INVALID_PHYSIC_ID;
    }

    return A3D_CreateSphere(modelid, radius, x, y, z, mass);
}
```

## Related

- [A3D_GetModelBoundingBox](A3D_GetModelBoundingBox): Find the box that holds a model, around its position.
- [A3D_CreateSphere](A3D_CreateSphere): Create a moving physics object shaped like a sphere.
