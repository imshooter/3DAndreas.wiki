[English](A3D_IsValidDiscTable) | [Español](A3D_IsValidDiscTable-es) | **Português** | [Русский](A3D_IsValidDiscTable-ru)

Se uma mesa de discos existe.

```pawn
native bool:A3D_IsValidDiscTable(DiscTable:tableid);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `DiscTable:tableid` | A mesa. |

## Retorno

- `true` quando a mesa existe.
- `false` quando a mesa não existe.

## Exemplo

Cria a mesa na primeira vez que ela é necessária.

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

## Relacionadas

- [A3D_CreateDiscTable](A3D_CreateDiscTable-pt-BR): Cria uma mesa de discos: círculos que deslizam num plano e batem uns nos outros, nas tabelas e nas caçapas da mesa, como bolas de sinuca vistas de cima, discos de hóquei ou pedras de curling.
- [A3D_DestroyDiscTable](A3D_DestroyDiscTable-pt-BR): Destrói uma mesa de discos com as tabelas, caçapas, discos e passos dela.
