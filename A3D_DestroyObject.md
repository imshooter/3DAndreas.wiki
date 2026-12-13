**English** | [Español](A3D_DestroyObject-es) | [Português](A3D_DestroyObject-pt-BR) | [Русский](A3D_DestroyObject-ru)

Destroy a physics object, a static object or a zone, and the global object that shows it.

Physics objects resting on it wake up and fall.

```pawn
native bool:A3D_DestroyObject(Physic:physicid);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `Physic:physicid` | Physics object to destroy. |

## Returns

- `true` when it was destroyed.
- `false` when `physicid` is not a physics object.

## Remarks

The global object the component created is destroyed with the body. A streamer object given with [A3D_AttachDynamicObject](A3D_AttachDynamicObject) is not, since the script owns it.

Ids are reused. After an object is destroyed, the next one created may get the same id, so set the variables that kept it to `INVALID_PHYSIC_ID`. Destroying `INVALID_PHYSIC_ID` does nothing.

Every object a script created is destroyed when the script unloads. It is safe to destroy an object inside its own callbacks.

## Example

Destroys every thrown object once it comes to rest.

```pawn
public A3D_OnStopped(Physic:physicid, Float:x, Float:y, Float:z) {
    A3D_DestroyObject(physicid);

    return 1;
}
```

## Related

- [A3D_IsValidObject](A3D_IsValidObject): Whether a physics object, a static object or a zone exists.
- [A3D_CreateObject](A3D_CreateObject): Create a moving physics object shaped like the collision of a model, or as `models.json` describes the model.
- [A3D_OnStopped](A3D_OnStopped): A moving physics object came to rest, or fell below `3dandreas.floor` and was stopped there.
