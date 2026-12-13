[English](A3D_IsValidDiscTable) | **Español** | [Português](A3D_IsValidDiscTable-pt-BR) | [Русский](A3D_IsValidDiscTable-ru)

Si existe una mesa de discos.

```pawn
native bool:A3D_IsValidDiscTable(DiscTable:tableid);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `DiscTable:tableid` | La mesa. |

## Devuelve

- `true` si la mesa existe.
- `false` si la mesa no existe.

## Ejemplo

Crea la mesa la primera vez que hace falta.

```pawn
static
    DiscTable:gTable = INVALID_DISC_TABLE_ID
;

stock DiscTable:GetGameTable() {
    if (!A3D_IsValidDiscTable(gTable)) {
        gTable = A3D_CreateDiscTable();
    }
    return gTable;
}
```

## Relacionado

- [A3D_CreateDiscTable](A3D_CreateDiscTable-es): Crea una mesa de discos: círculos que se deslizan sobre un plano y chocan entre sí, con las bandas y las troneras de la mesa, como bolas de billar vistas desde arriba, discos de hockey o piedras de curling.
- [A3D_DestroyDiscTable](A3D_DestroyDiscTable-es): Destruye una mesa de discos con sus bandas, troneras, discos y pasos.
