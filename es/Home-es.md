[English](Home) | **Español** | [Português](Home-pt-BR) | [Русский](Home-ru)

> [!NOTE]
> 3DAndreas es experimental y ya funciona en producción. Sus natives todavía pueden cambiar de una versión a otra. Fue hecho con Claude Opus 5.5, un modelo de [Anthropic](https://www.anthropic.com).

3DAndreas es un componente de open.mp que simula física sobre el mapa de San Andreas con [Jolt Physics](https://github.com/jrouwe/JoltPhysics), responde preguntas sobre ese mapa y encuentra rutas por él. Los objetos con física caen, ruedan, rebotan y flotan, y los jugadores los ven moverse. Los scripts preguntan qué toca un rayo, dónde está el suelo, qué cruza una forma, dónde hay agua, qué tiene un jugador en pantalla y cuál es el camino a cualquier lugar, por carretera o a pie.

## Demo

[![Demo de física de 3DAndreas en open.mp](https://img.youtube.com/vi/Szcq4VUscAc/maxresdefault.jpg)](https://youtu.be/Szcq4VUscAc)

Objetos con física movidos por 3DAndreas, grabados en el juego en un servidor open.mp. La imagen abre el video en YouTube.

Esta wiki describe la versión 0.9.0.

## Guías

- [Instalación](Installation-es): los archivos de una versión, el include y el primer arranque.
- [Configuración](Configuration-es): los ajustes de `config.json` y cuándo cambiarlos.
- [Objetos con física](Physics-Objects-es): objetos que se mueven, objetos estáticos y zonas, lo que ven los jugadores y cómo funciona la simulación.
- [Ajustes de modelos](Model-Settings-es): `models.json`, la forma y los valores con los que empieza cada modelo.
- [Consultas al mundo](World-Queries-es): qué ven los rayos, los barridos y los solapamientos, y qué responden.
- [La pantalla](Screen-es): cómo la cámara de un jugador se convierte en una pantalla en unidades de text draw.
- [Rutas](Routes-es): las carreteras y caminos del juego, cómo se encuentran las rutas y cómo se muestran a los jugadores.
- [Malla de navegación](Navigation-Mesh-es): por dónde puede caminar un peatón, cómo construirla y lo que cuesta.
- [Mesas de discos](Disc-Tables-es): tiradas de billar, discos de hockey y piedras de curling calculadas de una vez y reproducidas moviendo objetos.
- [Base de datos del mapa](Map-Database-es): qué contiene `world.db`, cómo construirlo y su formato.
- [Viniendo de ColAndreas](Coming-from-ColAndreas-es): las diferencias y la native que reemplaza cada función.
- [Rendimiento](Performance-es): lo que cuesta cada consulta y cada tipo de carga.

## Referencia

- [Funciones](Functions-es): cada native, el stock y los callbacks, por tema.
- [Filtros de colisión](Collision-Flags-es), [Tipos de impacto](Hit-Types-es), [Superficies](Surfaces-es), [Partes de vehículos](Vehicle-Parts-es), [Tipos de ruta](Route-Types-es) y [Giros](Turns-es): las constantes del include.

## Un primer script

Deja caer una caja delante de un jugador y le avisa cuando toca el suelo.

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

[`examples/playground.pwn`](https://github.com/imshooter/3DAndreas/blob/main/examples/playground.pwn), en el repositorio, es un filterscript con un comando para cada tipo de función, y [`examples/gps.pwn`](https://github.com/imshooter/3DAndreas/blob/main/examples/gps.pwn), un GPS que lleva a un jugador hasta el lugar que marca en el mapa.
