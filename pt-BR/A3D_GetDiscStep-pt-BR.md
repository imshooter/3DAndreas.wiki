[English](A3D_GetDiscStep) | [Español](A3D_GetDiscStep-es) | **Português** | [Русский](A3D_GetDiscStep-ru)

Um passo da última execução.

```pawn
native bool:A3D_GetDiscStep(
    DiscTable:tableid,
    step,
    &disc,
    &A3D_DISC_STEP:kind,
    &time,
    &Float:x,
    &Float:y,
    &next,
    &other,
    &Float:speed
);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `DiscTable:tableid` | A mesa. |
| `step` | O passo, contado a partir de `0`. |
| `&disc` | Disco do passo. |
| `&A3D_DISC_STEP:kind` | O que aconteceu. |
| `&time` | Milissegundos desde o início da execução. |
| `&Float:x` | Onde o disco está, no eixo X. |
| `&Float:y` | Onde o disco está, no eixo Y. |
| `&next` | O próximo passo do mesmo disco, que ele alcança em linha reta a uma velocidade só, ou `-1` quando ele para aqui. |
| `&other` | O outro disco de uma batida, a tabela ou a caçapa, ou `-1`. |
| `&Float:speed` | Velocidade de uma batida ou contra uma tabela, em m/s. |

## Retorno

- `true` quando o passo existe.
- `false` quando a mesa ou o passo não existem.

## Observações

Os passos de um disco são ligados pelo `next`, então o caminho inteiro de um disco é lido a partir do primeiro passo dele. [Mesas de discos](Disc-Tables-pt-BR#passos) explica o que cada tipo guarda em `other` e `speed`. O `speed` diz o quão forte foi uma batida ou uma tabela, por exemplo para o som que ela faz.

## Exemplo

Imprime os passos da última execução.

```pawn
static const gStepNames[A3D_DISC_STEP][] = {
    "move",
    "knock",
    "wall",
    "pocket"
};

stock PrintDiscSteps(DiscTable:tableid) {
    new
        count = A3D_GetDiscStepCount(tableid),
        disc,
        A3D_DISC_STEP:kind,
        time,
        Float:x,
        Float:y,
        next,
        other,
        Float:speed
    ;

    for (new i; i != count; ++i) {
        A3D_GetDiscStep(tableid, i, disc, kind, time, x, y, next, other, speed);
        printf("%5i ms  disc %i  %s at %.3f, %.3f", time, disc, gStepNames[kind], x, y);
    }
}
```

## Relacionadas

- [A3D_GetDiscStepCount](A3D_GetDiscStepCount-pt-BR): A quantidade de passos da última execução.
- [A3D_RunDiscTable](A3D_RunDiscTable-pt-BR): Põe um disco em movimento e calcula cada passo até todos os discos pararem, substituindo os passos da última execução.
