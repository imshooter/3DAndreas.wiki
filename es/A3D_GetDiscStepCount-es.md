[English](A3D_GetDiscStepCount) | **Español** | [Português](A3D_GetDiscStepCount-pt-BR) | [Русский](A3D_GetDiscStepCount-ru)

La cantidad de pasos de la última ejecución.

```pawn
native A3D_GetDiscStepCount(DiscTable:tableid);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `DiscTable:tableid` | La mesa. |

## Devuelve

- La cantidad de pasos.
- `0` si no hubo ninguna ejecución o si la mesa no existe.

## Ejemplo

Encuentra el disco que la bola blanca tocó primero, como piden las reglas del billar.

```pawn
stock GetFirstKnocked(DiscTable:tableid, cue) {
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
        if (disc == cue && kind == A3D_DISC_STEP_DISC) {
            return other;
        }
    }
    return -1;
}
```

## Relacionado

- [A3D_GetDiscStep](A3D_GetDiscStep-es): Un paso de la última ejecución.
- [A3D_RunDiscTable](A3D_RunDiscTable-es): Pone un disco en movimiento y calcula cada paso hasta que todos los discos se detienen, reemplazando los pasos de la última ejecución.
