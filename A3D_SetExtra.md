**English** | [Español](A3D_SetExtra-es) | [Português](A3D_SetExtra-pt-BR) | [Русский](A3D_SetExtra-ru)

Keep a number on a physics object, such as the item it stands for.

```pawn
native bool:A3D_SetExtra(Physic:physicid, slot, value);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `Physic:physicid` | Physics object to change. |
| `slot` | Slot of the number, from `0` to `7`, or an `A3D_EXTRA_KEY`. |
| `value` | Number to keep. |

## Returns

- `true` when the number was kept.
- `false` when `physicid` is not a physics object, or `slot` is out of range.

## Remarks

Every physics object holds eight numbers, from slot `0` to `7`, which start at `0` and are cleared when the object is destroyed. They let a callback find what an object stands for without a search, such as the item it is, the player who threw it or a streamer object.

A tagged value is kept with `_:` and read back with its tag.

Two scripts that use the same slot overwrite each other. A library keeps its numbers under a key of its own instead, `A3D_EXTRA_KEY(key)` with a key such as the three letters of its name, like `E_STREAMER_CUSTOM` for streamer items. An object holds as many keys as scripts give it, kept in a list made with its first key, and [A3D_HasExtra](A3D_HasExtra) tells a key that holds `0` from one never set.

## Example

Gives a thrown item back to its owner when it stops.

```pawn
#define THROWN_ITEM (0)
#define THROWN_BY (1)

stock Physic:ThrowItem(playerid, itemid, Float:x, Float:y, Float:z) {
    new const
        Physic:item = A3D_CreateBox(1271, 0.7, 0.8, 0.7, x, y, z, 0.0, 0.0, 0.0, 10.0)
    ;

    A3D_SetExtra(item, THROWN_ITEM, itemid);
    A3D_SetExtra(item, THROWN_BY, playerid);

    return item;
}

public A3D_OnStopped(Physic:physicid, Float:x, Float:y, Float:z) {
    SendClientMessage(
        A3D_GetExtra(physicid, THROWN_BY),
        -1,
        "Your item %i landed.", A3D_GetExtra(physicid, THROWN_ITEM)
    );

    return 1;
}
```

## Related

- [A3D_GetExtra](A3D_GetExtra): Read a number kept on a physics object with `A3D_SetExtra`.
- [A3D_HasExtra](A3D_HasExtra): Whether a physics object keeps a number in a slot.
- [A3D_RemoveExtra](A3D_RemoveExtra): Forget a number kept on a physics object.
- [A3D_OnCollided](A3D_OnCollided): A moving physics object hit something faster than its collision speed.
- [A3D_OnStopped](A3D_OnStopped): A moving physics object came to rest, or fell below `3dandreas.floor` and was stopped there.
