[English](A3D_DestroyDiscTable) | **Español** | [Português](A3D_DestroyDiscTable-pt-BR) | [Русский](A3D_DestroyDiscTable-ru)

Destruye una mesa de discos con sus bandas, troneras, discos y pasos.

```pawn
native bool:A3D_DestroyDiscTable(DiscTable:tableid);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `DiscTable:tableid` | La mesa. |

## Devuelve

- `true` si se destruyó la mesa.
- `false` si la mesa no existe.

## Observaciones

Su id puede pasar a la próxima mesa que se cree. Las mesas de un script se destruyen cuando este se descarga, así que un gamemode no tiene que destruir las suyas al reiniciarse.

## Ejemplo

Destruye la mesa de una partida que terminó.

```pawn
static
    DiscTable:gTable = INVALID_DISC_TABLE_ID
;

stock EndGame() {
    A3D_DestroyDiscTable(gTable);
    gTable = INVALID_DISC_TABLE_ID;
}
```

## Relacionado

- [A3D_CreateDiscTable](A3D_CreateDiscTable-es): Crea una mesa de discos: círculos que se deslizan sobre un plano y chocan entre sí, con las bandas y las troneras de la mesa, como bolas de billar vistas desde arriba, discos de hockey o piedras de curling.
- [A3D_IsValidDiscTable](A3D_IsValidDiscTable-es): Si existe una mesa de discos.
