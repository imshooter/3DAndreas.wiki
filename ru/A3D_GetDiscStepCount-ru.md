[English](A3D_GetDiscStepCount) | [Español](A3D_GetDiscStepCount-es) | [Português](A3D_GetDiscStepCount-pt-BR) | **Русский**

Число шагов последнего прогона.

```pawn
native A3D_GetDiscStepCount(DiscTable:tableid);
```

## Параметры

| Параметр | Описание |
| --- | --- |
| `DiscTable:tableid` | Стол. |

## Возвращает

- Число шагов.
- `0`, если прогона не было или стола нет.

## Пример

Находит диск, которого биток коснулся первым, как требуют правила бильярда.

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

## См. также

- [A3D_GetDiscStep](A3D_GetDiscStep-ru): Шаг последнего прогона.
- [A3D_RunDiscTable](A3D_RunDiscTable-ru): Запускает диск и рассчитывает каждый шаг, пока все диски не остановятся, заменяя шаги прошлого прогона.
