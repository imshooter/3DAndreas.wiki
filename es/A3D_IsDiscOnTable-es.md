[English](A3D_IsDiscOnTable) | **Español** | [Português](A3D_IsDiscOnTable-pt-BR) | [Русский](A3D_IsDiscOnTable-ru)

Si un disco está sobre la mesa.

```pawn
native bool:A3D_IsDiscOnTable(DiscTable:tableid, disc);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `DiscTable:tableid` | La mesa. |
| `disc` | El disco. |

## Devuelve

- `true` si el disco está sobre la mesa.
- `false` si está fuera de la mesa, o si la mesa o el disco no existen.

## Ejemplo

Cuenta los discos que siguen sobre la mesa.

```pawn
stock CountDiscsLeft(DiscTable:tableid, count) {
    new
        left
    ;

    for (new i; i != count; ++i) {
        if (A3D_IsDiscOnTable(tableid, i)) {
            ++left;
        }
    }
    return left;
}
```

## Relacionado

- [A3D_SetDiscOnTable](A3D_SetDiscOnTable-es): Vuelve a poner un disco en la mesa o lo saca de ella. Una ejecución saca los discos que caen en una tronera.
- [A3D_AddDiscPocket](A3D_AddDiscPocket-es): Añade una tronera. Un disco cuyo borde llega a menos de `radius` de su centro cae en ella y sale de la mesa.
