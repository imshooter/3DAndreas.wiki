[English](A3D_AddDiscWall) | [Español](A3D_AddDiscWall-es) | **Português** | [Русский](A3D_AddDiscWall-ru)

Adiciona uma tabela de um ponto a outro. Os discos quicam nos dois lados dela e nas pontas.

```pawn
native A3D_AddDiscWall(
    DiscTable:tableid,
    Float:fromX,
    Float:fromY,
    Float:toX,
    Float:toY,
    Float:bounce = 0.8,
    Float:keep = 0.95
);
```

## Parâmetros

| Parâmetro | Descrição | Padrão |
| --- | --- | --- |
| `DiscTable:tableid` | A mesa. | |
| `Float:fromX` | Uma ponta, no eixo X da mesa. | |
| `Float:fromY` | Uma ponta, no eixo Y. | |
| `Float:toX` | A outra ponta, no eixo X. | |
| `Float:toY` | A outra ponta, no eixo Y. | |
| `Float:bounce` | Parte da velocidade contra a tabela que volta. | `0.8` |
| `Float:keep` | Parte da velocidade ao longo da tabela que é mantida. | `0.95` |

## Retorno

- O índice da tabela, contado a partir de `0`.
- `-1` quando a mesa não existe ou um valor não é um número.

## Observações

Uma tabela não tem espessura, então um disco encosta nela com a borda, de qualquer um dos lados. As pontas são cantos arredondados, como as pontas das tabelas ao lado das caçapas de uma mesa de sinuca.

## Exemplo

Seis tabelas em volta de uma mesa, com vãos nos cantos e no meio dos lados compridos para as caçapas.

```pawn
stock AddCushions(DiscTable:tableid, Float:halfLength, Float:halfWidth, Float:gap) {
    A3D_AddDiscWall(tableid, -halfLength + gap, -halfWidth, -gap, -halfWidth);
    A3D_AddDiscWall(tableid, gap, -halfWidth, halfLength - gap, -halfWidth);
    A3D_AddDiscWall(tableid, -halfLength + gap, halfWidth, -gap, halfWidth);
    A3D_AddDiscWall(tableid, gap, halfWidth, halfLength - gap, halfWidth);
    A3D_AddDiscWall(tableid, -halfLength, -halfWidth + gap, -halfLength, halfWidth - gap);
    A3D_AddDiscWall(tableid, halfLength, -halfWidth + gap, halfLength, halfWidth - gap);
}
```

## Relacionadas

- [A3D_AddDiscPocket](A3D_AddDiscPocket-pt-BR): Adiciona uma caçapa. Um disco cuja borda chega a menos de `radius` do centro dela cai e sai da mesa.
- [A3D_CreateDiscTable](A3D_CreateDiscTable-pt-BR): Cria uma mesa de discos: círculos que deslizam num plano e batem uns nos outros, nas tabelas e nas caçapas da mesa, como bolas de sinuca vistas de cima, discos de hóquei ou pedras de curling.
