**English** | [Español](A3D_OnLeft-es) | [Português](A3D_OnLeft-pt-BR) | [Русский](A3D_OnLeft-ru)

A moving physics object left a zone.

```pawn
public A3D_OnLeft(Physic:zoneid, Physic:physicid)
```

## Parameters

| Parameter | Description |
| --- | --- |
| `Physic:zoneid` | Zone it left. |
| `Physic:physicid` | Physics object that left. |

## Remarks

The callback comes when an object that was inside a zone no longer overlaps it, in the script that created the zone. An object destroyed inside a zone, or a zone destroyed around an object, calls nothing.

## Example

Ends a round when the ball leaves the pitch.

```pawn
static
    Physic:gPitch
;

public OnGameModeInit() {
    gPitch = A3D_CreateZone(40.0, 25.0, 6.0, 1700.0, -2500.0, 15.5);

    return 1;
}

public A3D_OnLeft(Physic:zoneid, Physic:physicid) {
    if (zoneid != gPitch) {
        return 1;
    }

    SendClientMessageToAll(-1, "The ball is out.");
    A3D_SetPosition(physicid, 1700.0, -2500.0, 14.0);
    A3D_SetVelocity(physicid, 0.0, 0.0, 0.0);

    return 1;
}
```

## Related

- [A3D_OnEntered](A3D_OnEntered): A moving physics object entered a zone.
- [A3D_CreateZone](A3D_CreateZone): Create a box shaped zone that reports moving physics objects entering and leaving it.
- [A3D_CreateZoneSphere](A3D_CreateZoneSphere): Create a sphere shaped zone that reports moving physics objects entering and leaving it.
