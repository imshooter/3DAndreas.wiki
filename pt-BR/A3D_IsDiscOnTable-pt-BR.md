[English](A3D_IsDiscOnTable) | [Español](A3D_IsDiscOnTable-es) | **Português** | [Русский](A3D_IsDiscOnTable-ru)

Se um disco está na mesa.

```pawn
native bool:A3D_IsDiscOnTable(DiscTable:tableid, disc);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `DiscTable:tableid` | A mesa. |
| `disc` | O disco. |

## Retorno

- `true` quando o disco está na mesa.
- `false` quando está fora da mesa, ou a mesa ou o disco não existem.

## Exemplo

Conta os discos que ainda estão na mesa.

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

## Relacionadas

- [A3D_SetDiscOnTable](A3D_SetDiscOnTable-pt-BR): Põe um disco de volta na mesa ou tira ele dela. Uma execução tira os discos que caem numa caçapa.
- [A3D_AddDiscPocket](A3D_AddDiscPocket-pt-BR): Adiciona uma caçapa. Um disco cuja borda chega a menos de `radius` do centro dela cai e sai da mesa.
