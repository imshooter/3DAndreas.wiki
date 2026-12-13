[English](Installation) | **Español** | [Português](Installation-pt-BR) | [Русский](Installation-ru)

## Requisitos

- Un servidor open.mp para Windows o Linux. 3DAndreas se probó con open.mp 1.6.7 en Windows, Ubuntu 20.04, Debian 12 y Ubuntu 24.04. La versión de Linux necesita glibc 2.27 o posterior.
- Ningún plugin. El plugin streamer solo hace falta para mostrar los objetos con física mediante objetos del streamer.

## Archivos

Descarga la última versión en [Releases](https://github.com/imshooter/3DAndreas/releases) y extráela en la carpeta del servidor:

| Archivo | Para qué sirve |
| --- | --- |
| `components/3DAndreas.dll` o `components/3DAndreas.so` | El componente, para Windows o Linux. open.mp carga todos los componentes de la carpeta. |
| `qawno/include/3DAndreas.inc` | El include para los scripts. |
| `scriptfiles/3dandreas/world.db` | La [base de datos del mapa](Map-Database-es). |
| `scriptfiles/3dandreas/models.json` | Los [ajustes de modelos](Model-Settings-es): formas y valores de 203 modelos. |
| `scriptfiles/3dandreas/navmesh.db` | La [malla de navegación](Navigation-Mesh-es), opcional: por dónde puede caminar un peatón. Si no la pones, ahorras unos 65 MB de memoria. |
| `LICENSE.txt`, `LICENSE-Jolt.txt`, `LICENSE-Recast.txt` | Las licencias de 3DAndreas, de Jolt Physics y de Recast y Detour. |

## El include

```pawn
#include <open.mp>
#include <streamer>
#include <3DAndreas>
```

`streamer` es opcional. Si un script lo incluye antes de `3DAndreas`, el include añade la public que mueve los objetos del streamer para [A3D_AttachDynamicObject](A3D_AttachDynamicObject-es).

## El primer arranque

Al arrancar el servidor, el componente lee la base de datos y construye el mapa, después lee los ajustes de modelos y escribe dos líneas. Las rutas y la malla de navegación se preparan en hilos propios, y una tercera línea avisa cuando están listas, cerca de un segundo después:

```
3DAndreas 0.7.1: 38995 map objects from 11339 models, 307 water polygons and 179 surfaces of scriptfiles/3dandreas/world.db, read in 129 ms and built in 144 ms, 2 threads
3DAndreas 0.7.1: 203 models described by scriptfiles/3dandreas/models.json, read in 1.2 ms
3DAndreas 0.7.1: routes on 2304 road and 10913 path junctions, and 20695 tiles of navigation mesh in 56.9 MB, ready in 0.7 s
```

Sin `navmesh.db`, la tercera línea termina en `without scriptfiles/3dandreas/navmesh.db`. Una base de datos construida antes de la 0.7.0 no tiene caminos, así que no da rutas.

En su lugar pueden aparecer dos avisos:

- `scriptfiles/3dandreas/world.db could not be read, so bodies collide only with each other and with static bodies.` Falta la base de datos o está dañada, y tampoco se encontró una base de datos de ColAndreas. Los objetos con física siguen funcionando, pero el mapa está vacío.
- `... is a ColAndreas database, so hits carry no surface and there is no water.` El componente recurrió a `scriptfiles/colandreas/ColAndreas.cadb`. Consulta [Base de datos del mapa](Map-Database-es).

## Actualizar

Reemplaza el componente y el include, y vuelve a compilar los scripts para usar lo nuevo. Un script compilado con un include más antiguo sigue funcionando mientras las natives que llama conserven sus argumentos. Un argumento añadido al final de una native toma su valor por defecto en los scripts compilados antes.

## Siguiente paso

[Configuración](Configuration-es) lista los ajustes. [Objetos con física](Physics-Objects-es) y [Consultas al mundo](World-Queries-es) explican las dos mitades del componente.
