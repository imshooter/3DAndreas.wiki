[English](A3D_DestroyDiscTable) | [Español](A3D_DestroyDiscTable-es) | **Português** | [Русский](A3D_DestroyDiscTable-ru)

Destrói uma mesa de discos com as tabelas, caçapas, discos e passos dela.

```pawn
native bool:A3D_DestroyDiscTable(DiscTable:tableid);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `DiscTable:tableid` | A mesa. |

## Retorno

- `true` quando a mesa foi destruída.
- `false` quando a mesa não existe.

## Observações

O id dela pode ir para a próxima mesa criada. As mesas de um script são destruídas quando ele é descarregado, então um gamemode não precisa destruir as suas num reinício.

## Exemplo

Destrói a mesa de uma partida que acabou.

```pawn
static
    DiscTable:gTable = INVALID_DISC_TABLE_ID
;

stock EndGame() {
    A3D_DestroyDiscTable(gTable);
    gTable = INVALID_DISC_TABLE_ID;
}
```

## Relacionadas

- [A3D_CreateDiscTable](A3D_CreateDiscTable-pt-BR): Cria uma mesa de discos: círculos que deslizam num plano e batem uns nos outros, nas tabelas e nas caçapas da mesa, como bolas de sinuca vistas de cima, discos de hóquei ou pedras de curling.
- [A3D_IsValidDiscTable](A3D_IsValidDiscTable-pt-BR): Se uma mesa de discos existe.
