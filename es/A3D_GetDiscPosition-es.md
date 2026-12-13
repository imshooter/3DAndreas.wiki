[English](A3D_GetDiscPosition) | **Español** | [Português](A3D_GetDiscPosition-pt-BR) | [Русский](A3D_GetDiscPosition-ru)

Dónde está un disco, o dónde cayó.

```pawn
native bool:A3D_GetDiscPosition(DiscTable:tableid, disc, &Float:x, &Float:y);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `DiscTable:tableid` | La mesa. |
| `disc` | El disco. |
| `&Float:x` | Su centro, en el eje X de la mesa. |
| `&Float:y` | Su centro, en el eje Y. |

## Devuelve

- `true` si el disco existe.
- `false` si la mesa o el disco no existen.

## Ejemplo

Coloca el objeto de un disco donde está el disco, en una mesa cuyo centro está en `tableX`, `tableY` del mundo.

```pawn
stock ShowDisc(objectid, DiscTable:tableid, disc, Float:tableX, Float:tableY, Float:z) {
    new
        Float:x,
        Float:y
    ;

    if (A3D_GetDiscPosition(tableid, disc, x, y)) {
        SetObjectPos(objectid, tableX + x, tableY + y, z);
    }
}
```

## Relacionado

- [A3D_SetDiscPosition](A3D_SetDiscPosition-es): Coloca un disco. Una ejecución deja cada disco donde se detuvo.
- [A3D_GetDiscStep](A3D_GetDiscStep-es): Un paso de la última ejecución.
