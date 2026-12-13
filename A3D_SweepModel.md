**English** | [Español](A3D_SweepModel-es) | [Português](A3D_SweepModel-pt-BR) | [Русский](A3D_SweepModel-ru)

Move a model, as the game draws it, along a segment and find where it first touches something, such as an item lowered until it rests on a table or the ground.

```pawn
native bool:A3D_SweepModel(
    modelid,
    Float:startX,
    Float:startY,
    Float:startZ,
    Float:endX,
    Float:endY,
    Float:endZ,
    Float:rx,
    Float:ry,
    Float:rz,
    &Float:x,
    &Float:y,
    &Float:z,
    &A3D_HIT:type = A3D_HIT_MAP,
    &hitid = 0,
    &material = 0,
    worldid = -1,
    A3D_COLLIDE:flags = A3D_COLLIDE_ALL,
    interiorid = -1
);
```

## Parameters

| Parameter | Description | Default |
| --- | --- | --- |
| `modelid` | Model to move, custom models included. |  |
| `Float:startX` | Start of its position on the X axis. |  |
| `Float:startY` | Start on the Y axis. |  |
| `Float:startZ` | Start on the Z axis. |  |
| `Float:endX` | End of its position on the X axis. |  |
| `Float:endY` | End on the Y axis. |  |
| `Float:endZ` | End on the Z axis. |  |
| `Float:rx` | Rotation of the model on the X axis. |  |
| `Float:ry` | Rotation of the model on the Y axis. |  |
| `Float:rz` | Rotation of the model on the Z axis. |  |
| `&Float:x` | Position where it stops on the X axis, or the end when nothing is touched. |  |
| `&Float:y` | Position on the Y axis. |  |
| `&Float:z` | Position on the Z axis. |  |
| `&A3D_HIT:type` | What it touched. | `A3D_HIT_MAP` |
| `&hitid` | Model of the map object, or the physics object, static object, player, vehicle or actor touched. | `0` |
| `&material` | Surface of the game touched, see `A3D_GetMaterialName`. | `0` |
| `worldid` | Virtual world to look in, or `-1` for every world. | `-1` |
| `A3D_COLLIDE:flags` | What the model may touch. | `A3D_COLLIDE_ALL` |
| `interiorid` | Interior it applies to, or `-1` for every interior. | `-1` |

## Returns

- `true` when the model touched something.
- `false` when it reached the end, the database does not know how the model is drawn, or the rotation is not finite.

## Remarks

The model is the convex hull of what its .dff file draws, turned by the rotation, as [A3D_GetModelVisualBox](A3D_GetModelVisualBox) reads it. Where [A3D_SweepSphere](A3D_SweepSphere) moves a ball, this moves the shape the player sees, so an item stops with its own corner against a wall and rests on the edge of a table it hangs over. When nothing is touched, the end of the segment is written and the native returns `false`, so the point is always usable. It does not touch water.

A model that starts inside something stops where it starts. Something it only touches without being in its way, such as a wall it slides down or a floor it rises from, does not stop it, so a sweep forward that ends against a wall can be followed by a sweep down along it.

Two sweeps put an item down in front of a player. The first, forward from the hands, stops it short of walls and of tables as high as the hands, and the second, down, rests it on whatever lies under its whole shape. Each takes 0.5 to 5.5 microseconds, the most in downtown Los Santos, where the map is densest.

## Example

Puts a gun down in front of a player, forward from the hands and then down.

```pawn
#define GUN_MODEL                       (355)
#define DROP_DISTANCE                   (0.85)
#define HAND_HEIGHT                     (0.2)
#define DROP_DEPTH                      (3.0)

stock PutGunDown(playerid) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:angle,
        Float:rx,
        Float:ry,
        Float:rz
    ;

    GetPlayerPos(playerid, x, y, z);
    GetPlayerFacingAngle(playerid, angle);

    if (!A3D_GetModelRestRotation(GUN_MODEL, 90.0, 0.0, angle, rx, ry, rz)) {
        return INVALID_OBJECT_ID;
    }

    new const
        Float:handZ = z + HAND_HEIGHT,
        Float:frontX = x + DROP_DISTANCE * floatsin(-angle, degrees),
        Float:frontY = y + DROP_DISTANCE * floatcos(-angle, degrees)
    ;

    new
        Float:reachX,
        Float:reachY,
        Float:reachZ,
        Float:restX,
        Float:restY,
        Float:restZ
    ;

    A3D_SweepModel(
        GUN_MODEL, x, y, handZ,
        frontX, frontY, handZ,
        rx, ry, rz,
        reachX, reachY, reachZ,
        .flags = A3D_COLLIDE_MAP | A3D_COLLIDE_STATIC
    );

    new const bool:rests = A3D_SweepModel(
        GUN_MODEL, reachX, reachY, handZ,
        reachX, reachY, handZ - DROP_DEPTH,
        rx, ry, rz,
        restX, restY, restZ,
        .flags = A3D_COLLIDE_MAP | A3D_COLLIDE_STATIC
    );

    if (!rests) {
        return INVALID_OBJECT_ID;
    }

    return CreateObject(GUN_MODEL, restX, restY, restZ, rx, ry, rz);
}
```

## Related

- [A3D_SweepSphere](A3D_SweepSphere): Move a sphere along a segment and find where it first touches something.
- [A3D_GetModelRestRotation](A3D_GetModelRestRotation): Find how a model, as the game draws it, rests on level ground when it is laid there with a rotation.
- [A3D_GetModelVisualBox](A3D_GetModelVisualBox): Find the box that holds a model as the game draws it, around its position.
