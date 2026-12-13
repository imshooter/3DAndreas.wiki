[English](Disc-Tables) | **Español** | [Português](Disc-Tables-pt-BR) | [Русский](Disc-Tables-ru)

Una mesa de discos calcula en una sola llamada una tirada de billar, un disco sobre hielo o una piedra de curling. Sus discos se deslizan sobre una mesa plana propia, con bandas y troneras, y [A3D_RunDiscTable](A3D_RunDiscTable-es) sigue cada contacto hasta que todos se detienen. La respuesta es una lista de pasos, cada uno con un lugar y un tiempo. Entre dos pasos, un disco va en línea recta a una sola velocidad. Eso es justo lo que `MoveObject` dibuja en el cliente, así que un script envía a cada disco un movimiento por cada tramo de su recorrido, y todos los jugadores ven la misma tirada suave, sea cual sea su ping.

Una mesa no forma parte del mundo físico. No tiene gravedad, ni altura, ni mapa, y sus coordenadas son propias: un script pone su centro en algún lugar del mundo y lo suma a los lugares de los pasos.

## La regla de la velocidad

[A3D_CreateDiscTable](A3D_CreateDiscTable-es) recibe cuatro valores. Cada `step` segundos, la velocidad de un disco en movimiento baja `rolling + damping * speed` multiplicado por `step`. Así, `rolling` frena igual a todos los discos y `damping` frena más a los rápidos. Un disco más lento que `stop` se detiene. Entre dos bajadas, un disco conserva su velocidad, y los contactos se encuentran de forma exacta, no en las bajadas.

Con los valores por defecto, un disco lanzado a 1 m/s se desliza 2,27 metros y se detiene a los 6,2 segundos.

## Contactos

- Dos discos que chocan se reparten la velocidad a lo largo de la línea entre sus centros, como dos bolas del mismo peso. Sus valores de `bounce` se promedian: `1.0` devuelve toda la velocidad y `0.0`, nada.
- Una banda es un segmento sin grosor. Su `bounce` actúa sobre la velocidad hacia ella y su `keep`, sobre la velocidad a lo largo de ella. Sus extremos son esquinas redondeadas, como las puntas de las bandas junto a las troneras de una mesa de billar.
- Un disco cuyo borde llega a menos del radio de una tronera cae en ella y sale de la mesa.

## Pasos

Una ejecución da sus pasos en orden de tiempo, y se leen con [A3D_GetDiscStep](A3D_GetDiscStep-es). El primer paso de un disco es donde empieza a moverse, y el último, con `next` en `-1`, es donde se detiene o cae.

| Tipo | Qué pasó | `other` | `speed` |
| --- | --- | --- | --- |
| `A3D_DISC_STEP_MOVE` | El disco arranca, o su velocidad bajó. | `-1` | `0.0` |
| `A3D_DISC_STEP_DISC` | El disco chocó con otro. Ambos reciben un paso. | El otro disco | La velocidad con la que se acercaron |
| `A3D_DISC_STEP_WALL` | El disco tocó una banda o uno de sus extremos. | La banda | La velocidad hacia la banda |
| `A3D_DISC_STEP_POCKET` | El disco cayó en una tronera. | La tronera | `0.0` |

Una ejecución detiene todos los discos tras `limit` segundos, o cuando se acerca al máximo de pasos que puede guardar, así una tirada nunca se descontrola.

## Reproducir una ejecución

Reproduce una tirada con dos bolas de una mesa en el mundo, con un timer que envía a cada bola su siguiente movimiento cuando llega su momento.

```pawn
#include <open.mp>
#include <3DAndreas>

#define TABLE_X (0.0)
#define TABLE_Y (0.0)
#define TABLE_Z (3.0)

static
    DiscTable:gTable = INVALID_DISC_TABLE_ID,
    gBalls[2],
    gNext,
    gStart,
    gTimer
;

public OnFilterScriptInit() {
    gTable = A3D_CreateDiscTable();
    A3D_AddDiscWall(gTable, -1.0, -0.5, 1.0, -0.5);
    A3D_AddDiscWall(gTable, -1.0, 0.5, 1.0, 0.5);
    A3D_AddDiscWall(gTable, -1.0, -0.5, -1.0, 0.5);
    A3D_AddDiscWall(gTable, 1.0, -0.5, 1.0, 0.5);
    A3D_AddDisc(gTable, -0.5, 0.0, 0.028);
    A3D_AddDisc(gTable, 0.5, 0.0, 0.028);
    gBalls[0] = CreateObject(3003, TABLE_X - 0.5, TABLE_Y, TABLE_Z, 0.0, 0.0, 0.0);
    gBalls[1] = CreateObject(3002, TABLE_X + 0.5, TABLE_Y, TABLE_Z, 0.0, 0.0, 0.0);

    return 1;
}

public OnPlayerCommandText(playerid, cmdtext[]) {
    if (strcmp(cmdtext, "/shot", true) == 0) {
        if (A3D_RunDiscTable(gTable, 0, 3.0, 0.1) != 0) {
            gNext = 0;
            gStart = GetTickCount();
            KillTimer(gTimer);
            gTimer = SetTimer("PlayShot", 10, true);
        }

        return 1;
    }

    return 0;
}

forward PlayShot();
public PlayShot() {
    new const
        count = A3D_GetDiscStepCount(gTable),
        elapsed = GetTickCount() - gStart
    ;
    new
        disc,
        A3D_DISC_STEP:kind,
        time,
        Float:x,
        Float:y,
        next,
        other,
        Float:speed,
        nextTime,
        Float:nextX,
        Float:nextY,
        Float:distance
    ;

    while (gNext != count && A3D_GetDiscStep(gTable, gNext, disc, kind, time, x, y, next, other, speed) && time <= elapsed) {
        ++gNext;
        if (next == -1) {
            StopObject(gBalls[disc]);
            SetObjectPos(gBalls[disc], TABLE_X + x, TABLE_Y + y, kind == A3D_DISC_STEP_POCKET ? TABLE_Z - 1.0 : TABLE_Z);
            continue;
        }
        A3D_GetDiscStep(gTable, next, disc, kind, nextTime, nextX, nextY, next, other, speed);
        distance = VectorSize(nextX - x, nextY - y, 0.0);
        if (distance > 0.0) {
            MoveObject(gBalls[disc], TABLE_X + nextX, TABLE_Y + nextY, TABLE_Z, distance * 1000.0 / float(max(nextTime - time, 1)));
        }
    }
    if (gNext == count) {
        KillTimer(gTimer);
    }

    return 1;
}
```

## Límites

Los discos pesan lo mismo y no giran, así que una tirada no tiene efecto de retroceso, efecto lateral ni curva. Se quedan sobre la mesa, así que nada salta. Una ejecución empieza con un solo disco en movimiento.
