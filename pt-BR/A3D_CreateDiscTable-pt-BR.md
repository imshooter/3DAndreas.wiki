[English](A3D_CreateDiscTable) | [Español](A3D_CreateDiscTable-es) | **Português** | [Русский](A3D_CreateDiscTable-ru)

Cria uma mesa de discos: círculos que deslizam num plano e batem uns nos outros, nas tabelas e nas caçapas da mesa, como bolas de sinuca vistas de cima, discos de hóquei ou pedras de curling.

Uma mesa tem coordenadas próprias e não faz parte do mundo da física. Uma execução move um disco e calcula de uma vez cada contato até todos pararem, em passos que um script reproduz movendo objetos. Um disco em movimento anda em linha reta a uma velocidade só até o próximo passo, e a cada `step` segundos a velocidade dele cai `rolling + damping * speed` vezes `step`. Os discos têm o mesmo peso. A mesa dura até a `A3D_DestroyDiscTable` ou até o script que a criou ser descarregado.

```pawn
native DiscTable:A3D_CreateDiscTable(
    Float:rolling = 0.05,
    Float:damping = 0.3,
    Float:stop = 0.01,
    Float:step = 0.1
);
```

## Parâmetros

| Parâmetro | Descrição | Padrão |
| --- | --- | --- |
| `Float:rolling` | Velocidade perdida a cada segundo, seja qual for a velocidade, em m/s. | `0.05` |
| `Float:damping` | Parte da velocidade perdida a cada segundo. | `0.3` |
| `Float:stop` | Velocidade abaixo da qual um disco para, em m/s. | `0.01` |
| `Float:step` | Segundos entre duas quedas de velocidade. | `0.1` |

## Retorno

- A mesa.
- `INVALID_DISC_TABLE_ID` quando um valor é negativo ou não é um número, ou `step` não é maior que `0.0`.

## Observações

Com os valores padrão, um disco lançado a 1 m/s desliza 2,27 metros e para depois de 6,2 segundos. Um `step` menor acompanha a queda de velocidade mais de perto e gera mais passos. [Mesas de discos](Disc-Tables-pt-BR) explica como uma execução é reproduzida.

## Exemplo

Cria uma mesa de dois metros por um com uma tabela em cada lado.

```pawn
static
    DiscTable:gTable = INVALID_DISC_TABLE_ID
;

stock CreateGameTable() {
    gTable = A3D_CreateDiscTable(0.05, 0.3);
    A3D_AddDiscWall(gTable, -1.0, -0.5, 1.0, -0.5);
    A3D_AddDiscWall(gTable, -1.0, 0.5, 1.0, 0.5);
    A3D_AddDiscWall(gTable, -1.0, -0.5, -1.0, 0.5);
    A3D_AddDiscWall(gTable, 1.0, -0.5, 1.0, 0.5);
}
```

## Relacionadas

- [A3D_DestroyDiscTable](A3D_DestroyDiscTable-pt-BR): Destrói uma mesa de discos com as tabelas, caçapas, discos e passos dela.
- [A3D_AddDiscWall](A3D_AddDiscWall-pt-BR): Adiciona uma tabela de um ponto a outro. Os discos quicam nos dois lados dela e nas pontas.
- [A3D_AddDisc](A3D_AddDisc-pt-BR): Adiciona um disco na mesa.
- [A3D_RunDiscTable](A3D_RunDiscTable-pt-BR): Põe um disco em movimento e calcula cada passo até todos os discos pararem, substituindo os passos da última execução.
