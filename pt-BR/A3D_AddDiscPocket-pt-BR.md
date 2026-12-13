[English](A3D_AddDiscPocket) | [Español](A3D_AddDiscPocket-es) | **Português** | [Русский](A3D_AddDiscPocket-ru)

Adiciona uma caçapa. Um disco cuja borda chega a menos de `radius` do centro dela cai e sai da mesa.

```pawn
native A3D_AddDiscPocket(DiscTable:tableid, Float:x, Float:y, Float:radius);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `DiscTable:tableid` | A mesa. |
| `Float:x` | O centro, no eixo X da mesa. |
| `Float:y` | O centro, no eixo Y. |
| `Float:radius` | A que distância do centro a borda de um disco precisa chegar para ele cair. |

## Retorno

- O índice da caçapa, contado a partir de `0`.
- `-1` quando a mesa não existe, um valor não é um número ou o raio é negativo.

## Observações

Um disco que cai fica onde a borda dele alcançou a caçapa, fora da mesa, e o último passo dele é `A3D_DISC_STEP_POCKET`. A [A3D_SetDiscOnTable](A3D_SetDiscOnTable-pt-BR) coloca ele de volta.

## Exemplo

Seis caçapas, nos cantos e no meio dos lados compridos, para as tabelas da [A3D_AddDiscWall](A3D_AddDiscWall-pt-BR).

```pawn
stock AddPockets(DiscTable:tableid, Float:halfLength, Float:halfWidth, Float:radius) {
    for (new i; i != 3; ++i) {
        A3D_AddDiscPocket(tableid, halfLength * float(i - 1), -halfWidth, radius);
        A3D_AddDiscPocket(tableid, halfLength * float(i - 1), halfWidth, radius);
    }
}
```

## Relacionadas

- [A3D_AddDiscWall](A3D_AddDiscWall-pt-BR): Adiciona uma tabela de um ponto a outro. Os discos quicam nos dois lados dela e nas pontas.
- [A3D_IsDiscOnTable](A3D_IsDiscOnTable-pt-BR): Se um disco está na mesa.
