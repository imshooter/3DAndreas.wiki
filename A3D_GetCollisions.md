**English** | [Español](A3D_GetCollisions-es) | [Português](A3D_GetCollisions-pt-BR) | [Русский](A3D_GetCollisions-ru)

What a moving physics object collides with.

```pawn
native A3D_COLLIDE:A3D_GetCollisions(Physic:physicid);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `Physic:physicid` | Physics object to read. |

## Returns

- The flags.
- `0` when `physicid` is not a moving physics object.

## Example

```pawn
stock bool:CollidesWithPlayers(Physic:physicid) {
    return (A3D_GetCollisions(physicid) & A3D_COLLIDE_PLAYERS) != A3D_COLLIDE:0;
}
```

## Related

- [A3D_SetCollisions](A3D_SetCollisions): Choose what a moving physics object collides with.
