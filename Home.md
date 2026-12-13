**English** | [Español](Home-es) | [Português](Home-pt-BR) | [Русский](Home-ru)

> [!NOTE]
> 3DAndreas is experimental and already runs in production. Its natives may still change from one version to the next. It was made with Claude Opus 5.5, a model by [Anthropic](https://www.anthropic.com).

3DAndreas is an open.mp component that simulates physics on the map of San Andreas with [Jolt Physics](https://github.com/jrouwe/JoltPhysics), answers questions about that map and finds routes across it. Physics objects fall, roll, bounce and float, and players see them move. Scripts ask what a ray hits, where the ground is, what a shape overlaps, where the water lies, what a player has on screen, and the way to anywhere by road or on foot.

## Demo

[![Physics demo of 3DAndreas on open.mp](https://img.youtube.com/vi/Szcq4VUscAc/maxresdefault.jpg)](https://youtu.be/Szcq4VUscAc)

Physics objects moved by 3DAndreas, recorded in the game on an open.mp server. The picture opens the video on YouTube.

This wiki describes version 0.9.0.

## Guides

- [Installation](Installation): the files of a release, the include and the first start.
- [Configuration](Configuration): the settings in `config.json` and when to change them.
- [Physics objects](Physics-Objects): moving objects, static objects and zones, what players see, and how the simulation runs.
- [Model settings](Model-Settings): `models.json`, the shape and the values each model starts with.
- [World queries](World-Queries): what rays, sweeps and overlaps see and what they answer.
- [The screen](Screen): how the camera of a player becomes a screen in text draw units.
- [Routes](Routes): the roads and paths of the game, how routes are found and shown to players.
- [Navigation mesh](Navigation-Mesh): where a pedestrian can walk, how to build it and what it costs.
- [Tables of discs](Disc-Tables): shots of pool, pucks and curling stones worked out at once and played back with moves of objects.
- [Map database](Map-Database): what `world.db` holds, how to build it and its format.
- [Coming from ColAndreas](Coming-from-ColAndreas): the differences and the native that replaces each function.
- [Performance](Performance): what each query and each kind of load costs.

## Reference

- [Functions](Functions): every native, the stock and the callbacks, by subject.
- [Collision flags](Collision-Flags), [Hit types](Hit-Types), [Surfaces](Surfaces), [Vehicle parts](Vehicle-Parts), [Route types](Route-Types) and [Turns](Turns): the constants of the include.

## A first script

Drops a crate in front of a player and tells them when it lands.

```pawn
#include <open.mp>
#include <3DAndreas>

public OnPlayerCommandText(playerid, cmdtext[]) {
    if (strcmp(cmdtext, "/crate", true) == 0) {
        new
            Float:x,
            Float:y,
            Float:z,
            Float:angle,
            Physic:crate
        ;

        GetPlayerPos(playerid, x, y, z);
        GetPlayerFacingAngle(playerid, angle);
        crate = A3D_CreateObject(
            1220,

            x - 2.0 * floatsin(angle, degrees),
            y + 2.0 * floatcos(angle, degrees),
            z + 2.0,

            0.0,
            0.0,
            angle,
            20.0,
            GetPlayerVirtualWorld(playerid)
        );
        A3D_SetExtra(crate, 0, playerid);

        return 1;
    }

    return 0;
}

public A3D_OnStopped(Physic:physicid, Float:x, Float:y, Float:z) {
    SendClientMessage(A3D_GetExtra(physicid, 0), -1, "Your crate landed.");

    return 1;
}
```

[`examples/playground.pwn`](https://github.com/imshooter/3DAndreas/blob/main/examples/playground.pwn) in the repository is a filterscript with a command for each kind of feature, and [`examples/gps.pwn`](https://github.com/imshooter/3DAndreas/blob/main/examples/gps.pwn) a GPS that leads a player to the place they mark on the map.
