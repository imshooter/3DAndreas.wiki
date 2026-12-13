[English](A3D_SetDiscOnTable) | [Español](A3D_SetDiscOnTable-es) | **Português** | [Русский](A3D_SetDiscOnTable-ru)

Põe um disco de volta na mesa ou tira ele dela. Uma execução tira os discos que caem numa caçapa.

```pawn
native bool:A3D_SetDiscOnTable(DiscTable:tableid, disc, bool:onTable);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `DiscTable:tableid` | A mesa. |
| `disc` | O disco. |
| `bool:onTable` | Se ele está na mesa. |

## Retorno

- `true` quando o disco existe.
- `false` quando a mesa ou o disco não existem.

## Observações

Um disco fora da mesa não se move numa execução, e os outros discos atravessam ele.

## Exemplo

Põe a bola branca de volta no lugar dela depois que ela caiu.

```pawn
stock RespotCueBall(DiscTable:tableid, cue) {
    if (!A3D_IsDiscOnTable(tableid, cue)) {
        A3D_SetDiscOnTable(tableid, cue, true);
        A3D_SetDiscPosition(tableid, cue, -0.5, 0.0);
    }
}
```

## Relacionadas

- [A3D_IsDiscOnTable](A3D_IsDiscOnTable-pt-BR): Se um disco está na mesa.
- [A3D_AddDiscPocket](A3D_AddDiscPocket-pt-BR): Adiciona uma caçapa. Um disco cuja borda chega a menos de `radius` do centro dela cai e sai da mesa.
