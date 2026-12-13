[English](A3D_RunDiscTable) | **Español** | [Português](A3D_RunDiscTable-pt-BR) | [Русский](A3D_RunDiscTable-ru)

Pone un disco en movimiento y calcula cada paso hasta que todos los discos se detienen, reemplazando los pasos de la última ejecución.

Los pasos vienen en orden de tiempo. Cada disco que se mueve tiene un primer paso donde arranca, y uno más cada vez que cambia su velocidad: una bajada de velocidad, un choque, una banda o una tronera. Los contactos son exactos entre las bajadas de velocidad.

```pawn
native A3D_RunDiscTable(
    DiscTable:tableid,
    disc,
    Float:velocityX,
    Float:velocityY,
    Float:limit = 20.0,
    steps = 4096
);
```

## Parámetros

| Parámetro | Descripción | Por defecto |
| --- | --- | --- |
| `DiscTable:tableid` | La mesa. | |
| `disc` | El disco que se pone en movimiento. | |
| `Float:velocityX` | Su velocidad en el eje X, en m/s. | |
| `Float:velocityY` | Su velocidad en el eje Y, en m/s. | |
| `Float:limit` | Segundos tras los cuales se detienen todos los discos. | `20.0` |
| `steps` | Máximo de pasos que se guardan. La ejecución detiene todos los discos al acercarse a ese número. | `4096` |

## Devuelve

- La cantidad de pasos.
- `0` si la mesa o el disco no existen, si el disco está fuera de la mesa, si un valor no es un número, si `limit` no es mayor que `0.0` o si `steps` es menor que cuatro por cada disco.

## Observaciones

La ejecución se calcula de una vez, dentro de la native. Medido en un mismo ordenador, una salida de dieciséis discos en una mesa con seis bandas y seis troneras da 837 pasos en 0,38 ms. Una ejecución empieza desde donde la anterior dejó los discos. [Mesas de discos](Disc-Tables-es) explica cómo se reproducen sus pasos.

## Ejemplo

Golpea la bola blanca hacia un ángulo de la mesa.

```pawn
stock StrikeCueBall(DiscTable:tableid, cue, Float:angle, Float:speed) {
    return A3D_RunDiscTable(tableid, cue, speed * floatcos(angle, degrees), speed * floatsin(angle, degrees));
}
```

## Relacionado

- [A3D_GetDiscStepCount](A3D_GetDiscStepCount-es): La cantidad de pasos de la última ejecución.
- [A3D_GetDiscStep](A3D_GetDiscStep-es): Un paso de la última ejecución.
- [A3D_CreateDiscTable](A3D_CreateDiscTable-es): Crea una mesa de discos: círculos que se deslizan sobre un plano y chocan entre sí, con las bandas y las troneras de la mesa, como bolas de billar vistas desde arriba, discos de hockey o piedras de curling.
