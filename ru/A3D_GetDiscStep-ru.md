[English](A3D_GetDiscStep) | [Español](A3D_GetDiscStep-es) | [Português](A3D_GetDiscStep-pt-BR) | **Русский**

Шаг последнего прогона.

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

## Параметры

| Параметр | Описание |
| --- | --- |
| `DiscTable:tableid` | Стол. |
| `step` | Шаг, начиная с `0`. |
| `&disc` | Диск шага. |
| `&A3D_DISC_STEP:kind` | Что произошло. |
| `&time` | Миллисекунды от начала прогона. |
| `&Float:x` | Где находится диск по оси X. |
| `&Float:y` | Где находится диск по оси Y. |
| `&next` | Следующий шаг того же диска, до которого он доходит по прямой с одной скоростью, или `-1`, если здесь он останавливается. |
| `&other` | Другой диск при столкновении, борт или луза, либо `-1`. |
| `&Float:speed` | Скорость столкновения или удара о борт, в м/с. |

## Возвращает

- `true`, если шаг существует.
- `false`, если нет стола или шага.

## Примечания

Шаги диска связаны через `next`, поэтому весь путь диска читается начиная с его первого шага. Что каждый вид хранит в `other` и `speed`, описано на странице [Столы с дисками](Disc-Tables-ru#шаги). `speed` показывает, насколько сильным было столкновение или удар о борт, — например, для звука.

## Пример

Печатает шаги последнего прогона.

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

## См. также

- [A3D_GetDiscStepCount](A3D_GetDiscStepCount-ru): Число шагов последнего прогона.
- [A3D_RunDiscTable](A3D_RunDiscTable-ru): Запускает диск и рассчитывает каждый шаг, пока все диски не остановятся, заменяя шаги прошлого прогона.
