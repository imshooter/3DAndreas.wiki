[English](A3D_GetDiscStepCount) | [Español](A3D_GetDiscStepCount-es) | **Português** | [Русский](A3D_GetDiscStepCount-ru)

A quantidade de passos da última execução.

```pawn
native A3D_GetDiscStepCount(DiscTable:tableid);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `DiscTable:tableid` | A mesa. |

## Retorno

- A quantidade de passos.
- `0` quando não houve execução ou a mesa não existe.

## Exemplo

Acha o disco em que a bola branca bateu primeiro, como as regras da sinuca pedem.

```pawn
stock GetFirstKnocked(DiscTable:tableid, cue) {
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
        if (disc == cue && kind == A3D_DISC_STEP_DISC) {
            return other;
        }
    }
    return -1;
}
```

## Relacionadas

- [A3D_GetDiscStep](A3D_GetDiscStep-pt-BR): Um passo da última execução.
- [A3D_RunDiscTable](A3D_RunDiscTable-pt-BR): Põe um disco em movimento e calcula cada passo até todos os discos pararem, substituindo os passos da última execução.
