[English](A3D_OnRouteAdvanced) | [Español](A3D_OnRouteAdvanced-es) | [Português](A3D_OnRouteAdvanced-pt-BR) | **Русский**

Игрок продвинулся по показанному ему маршруту: изменился следующий поворот или расстояние до него.

Приходит не чаще пяти раз в секунду — когда меняется следующий поворот или расстояние до него проходит кратное десяти метрам, — и не приходит, пока игрок далеко от маршрута. Подходит для текста со следующим поворотом без таймера.

```pawn
public A3D_OnRouteAdvanced(
    playerid,
    Route:routeid,
    Float:remaining,
    A3D_TURN:turn,
    Float:turnDistance
)
```

## Параметры

| Параметр | Описание |
| --- | --- |
| `playerid` | Игрок, которому показан маршрут. |
| `Route:routeid` | Маршрут, по которому он идёт. |
| `Float:remaining` | Сколько осталось до конца маршрута, в метрах. |
| `A3D_TURN:turn` | Следующий поворот или `A3D_TURN_NONE`, если дальше конец. |
| `Float:turnDistance` | Расстояние до следующего поворота или до конца, если поворотов не осталось. |

## Примечания

Компонент проверяет пять раз в секунду и вызывает колбэк, когда меняется следующий поворот или расстояние до него проходит кратное десяти метрам, поэтому тексту со следующим поворотом таймер не нужен. Первый вызов приходит при первой проверке после показа маршрута, и ни одного — пока игрок далеко от маршрута. Вызывается в скрипте, который нашёл маршрут, а его возвращаемое значение не используется.

## Пример

Пишет следующий поворот в текстдрав игрока.

```pawn
static
    PlayerText:gTurnText[MAX_PLAYERS]
;

static const gTurnName[A3D_TURN][] = {
    "Arrive",
    "Keep left",
    "Turn left",
    "Sharp left",
    "Keep right",
    "Turn right",
    "Sharp right",
    "Turn back"
};

public A3D_OnRouteAdvanced(playerid, Route:routeid, Float:remaining, A3D_TURN:turn, Float:turnDistance) {
    PlayerTextDrawSetString(
        playerid,
        gTurnText[playerid],
        "%s in %i m~n~%.1f km to go",
        gTurnName[turn],
        floatround(turnDistance),
        remaining / 1000.0
    );

    return 1;
}
```

## См. также

- [A3D_ShowRouteForPlayer](A3D_ShowRouteForPlayer-ru): Показывает маршрут на радаре и карте игрока линией, которая движется вместе с ним.
- [A3D_GetRouteProgress](A3D_GetRouteProgress-ru): Находит, где точка находится на маршруте: сколько осталось, как далеко она от маршрута и какой следующий поворот.
- [A3D_OnRouteLeft](A3D_OnRouteLeft-ru): Игрок сбился с показанного ему маршрута.
