[English](A3D_GetDiscStep) | **Español** | [Português](A3D_GetDiscStep-pt-BR) | [Русский](A3D_GetDiscStep-ru)

Un paso de la última ejecución.

```pawn
native bool:A3D_GetDiscStep(
    DiscTable:tableid,
    step,
    &disc,
    &A3D_DISC_STEP:kind,
    &time,
    &Float:x,
    &Float:y,
    &next,
    &other,
    &Float:speed
);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `DiscTable:tableid` | La mesa. |
| `step` | El paso, contando desde `0`. |
| `&disc` | Disco del paso. |
| `&A3D_DISC_STEP:kind` | Qué pasó. |
| `&time` | Milisegundos desde el inicio de la ejecución. |
| `&Float:x` | Dónde está el disco, en el eje X. |
| `&Float:y` | Dónde está el disco, en el eje Y. |
| `&next` | El siguiente paso del mismo disco, al que llega en línea recta a una sola velocidad, o `-1` si se detiene aquí. |
| `&other` | El otro disco de un choque, la banda o la tronera, o `-1`. |
| `&Float:speed` | Velocidad de un choque o hacia una banda, en m/s. |

## Devuelve

- `true` si el paso existe.
- `false` si la mesa o el paso no existen.

## Observaciones

Los pasos de un disco se enlazan mediante `next`, así que todo el recorrido de un disco se lee desde su primer paso. [Mesas de discos](Disc-Tables-es#pasos) explica qué contiene cada tipo en `other` y `speed`. `speed` dice lo fuerte que fue un choque o un golpe contra la banda, por ejemplo para el sonido que hace.

## Ejemplo

Imprime los pasos de la última ejecución.

```pawn
static const gStepNames[A3D_DISC_STEP][] = {
    "move",
    "knock",
    "wall",
    "pocket"
};

stock PrintDiscSteps(DiscTable:tableid) {
    new
        count = A3D_GetDiscStepCount(tableid),
        disc,
        A3D_DISC_STEP:kind,
        time,
        Float:x,
        Float:y,
        next,
        other,
        Float:speed
    ;

    for (new i; i != count; ++i) {
        A3D_GetDiscStep(tableid, i, disc, kind, time, x, y, next, other, speed);
        printf("%5i ms  disc %i  %s at %.3f, %.3f", time, disc, gStepNames[kind], x, y);
    }
}
```

## Relacionado

- [A3D_GetDiscStepCount](A3D_GetDiscStepCount-es): La cantidad de pasos de la última ejecución.
- [A3D_RunDiscTable](A3D_RunDiscTable-es): Pone un disco en movimiento y calcula cada paso hasta que todos los discos se detienen, reemplazando los pasos de la última ejecución.
