Create a moving physics object shaped like the collision of a model.

```pawn
native Physic:A3D_CreateObject(
    modelid,
    Float:x,
    Float:y,
    Float:z,
    Float:rx = 0.0,
    Float:ry = 0.0,
    Float:rz = 0.0,
    Float:mass = 1.0,
    worldid = -1
);
```

## Parameters

| Parameter | Description | Default |
| --- | --- | --- |
| `modelid` | Model shown, and whose collision gives the shape. |  |
| `Float:x` | Position on the X axis. |  |
| `Float:y` | Position on the Y axis. |  |
| `Float:z` | Position on the Z axis. |  |
| `Float:rx` | Rotation on the X axis. | `0.0` |
| `Float:ry` | Rotation on the Y axis. | `0.0` |
| `Float:rz` | Rotation on the Z axis. | `0.0` |
| `Float:mass` | Mass in kilograms. | `1.0` |
| `worldid` | Virtual world it collides in, or `-1` for every world. | `-1` |

## Returns

- The physics object.
- `INVALID_PHYSIC_ID` when the model has no collision, or the world is full.

## Remarks

The body moves with the convex hull of the collision of the model, or with its only sphere or box when the collision holds just one. A hollow model, such as a bin or a crate with an open top, moves as a solid block. Something that never moves keeps its exact collision with [A3D_CreateStaticObject](A3D_CreateStaticObject).

The model must be in the [map database](Map-Database). It holds every model of the game and the models SA-MP adds, but not the models a server adds with `AddSimpleModel`, which give `INVALID_PHYSIC_ID`.

The component creates a global object of the same model and moves it with the body. A global object shows in every virtual world. To show the object in one world only, create the body with `-1` as the model and hand a streamer object to [A3D_AttachDynamicObject](A3D_AttachDynamicObject).

A new object is awake and falls at once. It starts with a friction of `0.5`, a bounce of `0.3`, a damping of `0.1` and `0.3` and the standard gravity. A mass of `0.0` or less counts as one kilogram. Fast objects are swept along their path on every step, so they do not pass through thin walls.

The object belongs to the script that created it. [A3D_OnCollided](A3D_OnCollided) and [A3D_OnStopped](A3D_OnStopped) are called in that script, and the object is destroyed when that script unloads.

## Example

Drops a traffic cone with the physics the game gives it.

```pawn
public OnPlayerCommandText(playerid, cmdtext[]) {
    if (strcmp(cmdtext, "/cone", true) == 0) {
        new
            Float:x,
            Float:y,
            Float:z,
            Float:mass,
            Float:bounce,
            Float:buoyancy,
            Float:damping,
            Physic:cone
        ;

        GetPlayerPos(playerid, x, y, z);
        A3D_GetModelPhysics(1238, mass, bounce, buoyancy, damping);
        cone = A3D_CreateObject(1238, x, y + 2.0, z + 1.0, 0.0, 0.0, 0.0, mass, GetPlayerVirtualWorld(playerid));

        if (cone == INVALID_PHYSIC_ID) {
            return 1;
        }

        A3D_SetBounce(cone, bounce);
        A3D_SetDamping(cone, damping, 0.3);

        return 1;
    }

    return 0;
}
```

## Related

- [A3D_CreateSphere](A3D_CreateSphere): Create a moving physics object shaped like a sphere.
- [A3D_CreateBox](A3D_CreateBox): Create a moving physics object shaped like a box.
- [A3D_CreateStaticObject](A3D_CreateStaticObject): Create a physics object that never moves, shaped like the collision of a model.
- [A3D_GetModelPhysics](A3D_GetModelPhysics): Find how the game moves a model that can be knocked over, such as a bin or a crate, in the values the natives of this include take.
- [A3D_AttachDynamicObject](A3D_AttachDynamicObject): Show a moving physics object with a streamer object instead of a global object.
- [A3D_DestroyObject](A3D_DestroyObject): Destroy a physics object, a static object or a zone, and the global object that shows it.
