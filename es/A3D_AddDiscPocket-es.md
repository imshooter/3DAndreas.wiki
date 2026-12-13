[English](A3D_AddDiscPocket) | **Español** | [Português](A3D_AddDiscPocket-pt-BR) | [Русский](A3D_AddDiscPocket-ru)

Añade una tronera. Un disco cuyo borde llega a menos de `radius` de su centro cae en ella y sale de la mesa.

```pawn
native A3D_AddDiscPocket(DiscTable:tableid, Float:x, Float:y, Float:radius);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `DiscTable:tableid` | La mesa. |
| `Float:x` | El centro, en el eje X de la mesa. |
| `Float:y` | El centro, en el eje Y. |
| `Float:radius` | A qué distancia del centro tiene que llegar el borde de un disco para que caiga. |

## Devuelve

- El índice de la tronera, contando desde `0`.
- `-1` si la mesa no existe, si un valor no es un número o si el radio es negativo.

## Observaciones

Un disco que cae se queda donde su borde alcanzó la tronera, fuera de la mesa, y su último paso es `A3D_DISC_STEP_POCKET`. [A3D_SetDiscOnTable](A3D_SetDiscOnTable-es) lo devuelve a la mesa.

## Ejemplo

Seis troneras, en las esquinas y en el centro de los lados largos, para las bandas de [A3D_AddDiscWall](A3D_AddDiscWall-es).

```pawn
stock AddPockets(DiscTable:tableid, Float:halfLength, Float:halfWidth, Float:radius) {
    for (new i; i != 3; ++i) {
        A3D_AddDiscPocket(tableid, halfLength * float(i - 1), -halfWidth, radius);
        A3D_AddDiscPocket(tableid, halfLength * float(i - 1), halfWidth, radius);
    }
}
```

## Relacionado

- [A3D_AddDiscWall](A3D_AddDiscWall-es): Añade una banda de un punto a otro. Los discos rebotan en sus dos lados y en sus extremos.
- [A3D_IsDiscOnTable](A3D_IsDiscOnTable-es): Si un disco está sobre la mesa.
