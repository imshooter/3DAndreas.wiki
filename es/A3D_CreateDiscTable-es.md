[English](A3D_CreateDiscTable) | **Español** | [Português](A3D_CreateDiscTable-pt-BR) | [Русский](A3D_CreateDiscTable-ru)

Crea una mesa de discos: círculos que se deslizan sobre un plano y chocan entre sí, con las bandas y las troneras de la mesa, como bolas de billar vistas desde arriba, discos de hockey o piedras de curling.

Una mesa tiene sus propias coordenadas y no forma parte del mundo físico. Una ejecución mueve un disco y calcula de una vez cada contacto hasta que todos se detienen, en pasos que un script reproduce moviendo objetos. Un disco en movimiento va en línea recta a una sola velocidad hasta el siguiente paso, y cada `step` segundos su velocidad baja `rolling + damping * speed` multiplicado por `step`. Los discos pesan lo mismo. La mesa dura hasta `A3D_DestroyDiscTable` o hasta que se descarga el script que la creó.

```pawn
native DiscTable:A3D_CreateDiscTable(
    Float:rolling = 0.05,
    Float:damping = 0.3,
    Float:stop = 0.01,
    Float:step = 0.1
);
```

## Parámetros

| Parámetro | Descripción | Por defecto |
| --- | --- | --- |
| `Float:rolling` | Velocidad que se pierde cada segundo, sea cual sea la velocidad, en m/s. | `0.05` |
| `Float:damping` | Parte de la velocidad que se pierde cada segundo. | `0.3` |
| `Float:stop` | Velocidad por debajo de la cual un disco se detiene, en m/s. | `0.01` |
| `Float:step` | Segundos entre dos bajadas de velocidad. | `0.1` |

## Devuelve

- La mesa.
- `INVALID_DISC_TABLE_ID` si un valor es negativo o no es un número, o si `step` no es mayor que `0.0`.

## Observaciones

Con los valores por defecto, un disco lanzado a 1 m/s se desliza 2,27 metros y se detiene a los 6,2 segundos. Un `step` más pequeño sigue más de cerca la bajada de velocidad y da más pasos. [Mesas de discos](Disc-Tables-es) explica cómo se reproduce una ejecución.

## Ejemplo

Crea una mesa de dos metros por uno con una banda en cada lado.

```pawn
static
    DiscTable:gTable = INVALID_DISC_TABLE_ID
;

stock CreateGameTable() {
    gTable = A3D_CreateDiscTable(0.05, 0.3);
    A3D_AddDiscWall(gTable, -1.0, -0.5, 1.0, -0.5);
    A3D_AddDiscWall(gTable, -1.0, 0.5, 1.0, 0.5);
    A3D_AddDiscWall(gTable, -1.0, -0.5, -1.0, 0.5);
    A3D_AddDiscWall(gTable, 1.0, -0.5, 1.0, 0.5);
}
```

## Relacionado

- [A3D_DestroyDiscTable](A3D_DestroyDiscTable-es): Destruye una mesa de discos con sus bandas, troneras, discos y pasos.
- [A3D_AddDiscWall](A3D_AddDiscWall-es): Añade una banda de un punto a otro. Los discos rebotan en sus dos lados y en sus extremos.
- [A3D_AddDisc](A3D_AddDisc-es): Añade un disco a la mesa.
- [A3D_RunDiscTable](A3D_RunDiscTable-es): Pone un disco en movimiento y calcula cada paso hasta que todos los discos se detienen, reemplazando los pasos de la última ejecución.
