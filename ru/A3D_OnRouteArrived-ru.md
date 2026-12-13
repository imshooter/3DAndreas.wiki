[English](A3D_OnRouteArrived) | [Español](A3D_OnRouteArrived-es) | [Português](A3D_OnRouteArrived-pt-BR) | **Русский**

Игрок добрался до конца показанного ему маршрута. Маршрут остаётся на карте, пока его не скроют или не удалят.

```pawn
public A3D_OnRouteArrived(playerid, Route:routeid)
```

## Параметры

| Параметр | Описание |
| --- | --- |
| `playerid` | Прибывший игрок. |
| `Route:routeid` | Маршрут, по которому он шёл. |

## Примечания

Игрок прибыл, когда конец маршрута меньше чем в 15 метрах впереди него по маршруту и сам он не дальше 30 метров от маршрута. Колбэк приходит один раз при каждом показе маршрута, в скрипте, который его нашёл, а его возвращаемое значение не используется. Маршрут остаётся на карте, пока скрипт его не скроет или не удалит.

## Пример

```pawn
public A3D_OnRouteArrived(playerid, Route:routeid) {
    A3D_DestroyRoute(routeid);
    GameTextForPlayer(playerid, "~g~You arrived", 3000, 3);

    return 1;
}
```

## См. также

- [A3D_ShowRouteForPlayer](A3D_ShowRouteForPlayer-ru): Показывает маршрут на радаре и карте игрока линией, которая движется вместе с ним.
- [A3D_OnRouteLeft](A3D_OnRouteLeft-ru): Игрок сбился с показанного ему маршрута.
- [A3D_GetRouteProgress](A3D_GetRouteProgress-ru): Находит, где точка находится на маршруте: сколько осталось, как далеко она от маршрута и какой следующий поворот.
