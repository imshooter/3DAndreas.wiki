**English** | [Español](Installation-es) | [Português](Installation-pt-BR) | [Русский](Installation-ru)

## Requirements

- An open.mp server for Windows or Linux. 3DAndreas was tested with open.mp 1.6.7 on Windows, Ubuntu 20.04, Debian 12 and Ubuntu 24.04. The Linux build needs glibc 2.27 or later.
- No plugin. The streamer plugin is needed only to show physics objects with streamer objects.

## Files

Download the latest release from [Releases](https://github.com/imshooter/3DAndreas/releases) and extract it into the folder of the server:

| File | Purpose |
| --- | --- |
| `components/3DAndreas.dll` or `components/3DAndreas.so` | The component, for Windows or Linux. open.mp loads every component of the folder. |
| `qawno/include/3DAndreas.inc` | The include for scripts. |
| `scriptfiles/3dandreas/world.db` | The [map database](Map-Database). |
| `scriptfiles/3dandreas/models.json` | The [model settings](Model-Settings): shapes and values of 203 models. |
| `scriptfiles/3dandreas/navmesh.db` | The [navigation mesh](Navigation-Mesh), optional: where a pedestrian can walk. Leave it out to save about 65 MB of memory. |
| `LICENSE.txt`, `LICENSE-Jolt.txt`, `LICENSE-Recast.txt` | The licenses of 3DAndreas, of Jolt Physics and of Recast and Detour. |

## The include

```pawn
#include <open.mp>
#include <streamer>
#include <3DAndreas>
```

`streamer` is optional. When a script includes it before `3DAndreas`, the include adds the public that moves streamer objects for [A3D_AttachDynamicObject](A3D_AttachDynamicObject).

## The first start

The component reads the database and builds the map when the server starts, then reads the model settings, and writes two lines. The routes and the navigation mesh are made ready on threads of their own, and a third line tells when they are, about a second later:

```
3DAndreas 0.7.1: 38995 map objects from 11339 models, 307 water polygons and 179 surfaces of scriptfiles/3dandreas/world.db, read in 129 ms and built in 144 ms, 2 threads
3DAndreas 0.7.1: 203 models described by scriptfiles/3dandreas/models.json, read in 1.2 ms
3DAndreas 0.7.1: routes on 2304 road and 10913 path junctions, and 20695 tiles of navigation mesh in 56.9 MB, ready in 0.7 s
```

Without `navmesh.db`, the third line ends with `without scriptfiles/3dandreas/navmesh.db` instead. A database built before 0.7.0 holds no paths, so it gives no routes.

Two warnings may come instead:

- `scriptfiles/3dandreas/world.db could not be read, so bodies collide only with each other and with static bodies.` The database is missing or damaged, and no ColAndreas database was found either. Physics objects still work, but the map is empty.
- `... is a ColAndreas database, so hits carry no surface and there is no water.` The component fell back to `scriptfiles/colandreas/ColAndreas.cadb`. See [Map database](Map-Database).

## Updating

Replace the component and the include, then recompile the scripts to use what is new. A script compiled with an older include keeps working as long as the natives it calls kept their arguments. An argument added at the end of a native takes its default in scripts compiled before it.

## Next

[Configuration](Configuration) lists the settings. [Physics objects](Physics-Objects) and [World queries](World-Queries) explain the two halves of the component.
