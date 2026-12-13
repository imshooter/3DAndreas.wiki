[English](A3D_RunDiscTable) | [Español](A3D_RunDiscTable-es) | **Português** | [Русский](A3D_RunDiscTable-ru)

Põe um disco em movimento e calcula cada passo até todos os discos pararem, substituindo os passos da última execução.

Os passos vêm em ordem de tempo. Cada disco que se move tem um primeiro passo onde começa e mais um sempre que a velocidade dele muda: uma queda de velocidade, uma batida, uma tabela ou uma caçapa. Os contatos são exatos entre as quedas de velocidade.

```pawn
native A3D_RunDiscTable(
    DiscTable:tableid,
    disc,
    Float:velocityX,
    Float:velocityY,
    Float:limit = 20.0,
    steps = 4096
);
```

## Parâmetros

| Parâmetro | Descrição | Padrão |
| --- | --- | --- |
| `DiscTable:tableid` | A mesa. | |
| `disc` | O disco posto em movimento. | |
| `Float:velocityX` | A velocidade dele no eixo X, em m/s. | |
| `Float:velocityY` | A velocidade dele no eixo Y, em m/s. | |
| `Float:limit` | Segundos depois dos quais todos os discos param. | `20.0` |
| `steps` | Máximo de passos guardados. A execução para todos os discos quando chega perto disso. | `4096` |

## Retorno

- A quantidade de passos.
- `0` quando a mesa ou o disco não existem, o disco está fora da mesa, um valor não é um número, `limit` não é maior que `0.0` ou `steps` é menor que quatro por disco.

## Observações

A execução é calculada de uma vez, dentro da native. Medido num mesmo computador, uma saída de dezesseis discos numa mesa com seis tabelas e seis caçapas dá 837 passos em 0,38 ms. Uma execução começa de onde a anterior deixou os discos. [Mesas de discos](Disc-Tables-pt-BR) explica como os passos dela são reproduzidos.

## Exemplo

Bate a bola branca na direção de um ângulo da mesa.

```pawn
stock StrikeCueBall(DiscTable:tableid, cue, Float:angle, Float:speed) {
    return A3D_RunDiscTable(tableid, cue, speed * floatcos(angle, degrees), speed * floatsin(angle, degrees));
}
```

## Relacionadas

- [A3D_GetDiscStepCount](A3D_GetDiscStepCount-pt-BR): A quantidade de passos da última execução.
- [A3D_GetDiscStep](A3D_GetDiscStep-pt-BR): Um passo da última execução.
- [A3D_CreateDiscTable](A3D_CreateDiscTable-pt-BR): Cria uma mesa de discos: círculos que deslizam num plano e batem uns nos outros, nas tabelas e nas caçapas da mesa, como bolas de sinuca vistas de cima, discos de hóquei ou pedras de curling.
