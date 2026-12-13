[English](A3D_SetDiscOnTable) | **Español** | [Português](A3D_SetDiscOnTable-pt-BR) | [Русский](A3D_SetDiscOnTable-ru)

Vuelve a poner un disco en la mesa o lo saca de ella. Una ejecución saca los discos que caen en una tronera.

```pawn
native bool:A3D_SetDiscOnTable(DiscTable:tableid, disc, bool:onTable);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `DiscTable:tableid` | La mesa. |
| `disc` | El disco. |
| `bool:onTable` | Si está sobre la mesa. |

## Devuelve

- `true` si el disco existe.
- `false` si la mesa o el disco no existen.

## Observaciones

Un disco fuera de la mesa no se mueve en una ejecución, y los demás discos lo atraviesan.

## Ejemplo

Devuelve la bola blanca a su punto después de que cayó.

```pawn
stock RespotCueBall(DiscTable:tableid, cue) {
    if (!A3D_IsDiscOnTable(tableid, cue)) {
        A3D_SetDiscOnTable(tableid, cue, true);
        A3D_SetDiscPosition(tableid, cue, -0.5, 0.0);
    }
}
```

## Relacionado

- [A3D_IsDiscOnTable](A3D_IsDiscOnTable-es): Si un disco está sobre la mesa.
- [A3D_AddDiscPocket](A3D_AddDiscPocket-es): Añade una tronera. Un disco cuyo borde llega a menos de `radius` de su centro cae en ella y sale de la mesa.
