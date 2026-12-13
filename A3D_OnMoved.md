**English** | [Español](A3D_OnMoved-es) | [Português](A3D_OnMoved-pt-BR) | [Русский](A3D_OnMoved-ru)

A static object or zone reached the end of the move `A3D_MoveObject` gave it.

```pawn
public A3D_OnMoved(Physic:physicid)
```

## Parameters

| Parameter | Description |
| --- | --- |
| `Physic:physicid` | Static object or zone that arrived. |

## Remarks

The body stands exactly where the move ends, with its rotation. A move ended by [A3D_StopObject](A3D_StopObject), [A3D_SetPosition](A3D_SetPosition) or [A3D_SetRotation](A3D_SetRotation) does not call it.

It is called in the script that created the body.

## Example

Sends a lift back down once it reaches the roof.

```pawn
new
    gLift,
    Physic:gLiftBody,
    Float:gLiftX,
    Float:gLiftY,
    Float:gLiftZ
;

public A3D_OnMoved(Physic:physicid) {
    if (physicid == gLiftBody) {
        MoveObject(gLift, gLiftX, gLiftY, gLiftZ, 2.0);
        A3D_MoveObject(gLiftBody, gLiftX, gLiftY, gLiftZ, 2.0);
    }

    return 1;
}
```

## Related

- [A3D_MoveObject](A3D_MoveObject): Move a static object or zone in a straight line at a speed, as `MoveObject` moves an object.
- [A3D_StopObject](A3D_StopObject): End the move `A3D_MoveObject` gave a static object or zone, where it is now.
