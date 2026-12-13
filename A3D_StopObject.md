**English** | [Español](A3D_StopObject-es) | [Português](A3D_StopObject-pt-BR) | [Русский](A3D_StopObject-ru)

End the move `A3D_MoveObject` gave a static object or zone, where it is now.

```pawn
native bool:A3D_StopObject(Physic:physicid);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `Physic:physicid` | Static object or zone to stop. |

## Returns

- `true` when it was moving.
- `false` when it was not.

## Remarks

The body stays where the move left it, and [A3D_OnMoved](A3D_OnMoved) is not called. What rested on it stops riding along.

## Example

Stops a gate halfway with its object.

```pawn
stock StopGate(gate, Physic:gateBody) {
    StopObject(gate);
    A3D_StopObject(gateBody);
}
```

## Related

- [A3D_MoveObject](A3D_MoveObject): Move a static object or zone in a straight line at a speed, as `MoveObject` moves an object.
- [A3D_IsMoving](A3D_IsMoving): Whether a moving physics object is awake, or a static object or zone is on the way of `A3D_MoveObject`.
