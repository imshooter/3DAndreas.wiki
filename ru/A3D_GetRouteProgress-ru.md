[English](A3D_GetRouteProgress) | [Español](A3D_GetRouteProgress-es) | [Português](A3D_GetRouteProgress-pt-BR) | **Русский**

Находит, где точка находится на маршруте: сколько осталось, как далеко она от маршрута и какой следующий поворот.

Точка привязывается к ближайшей части маршрута, а там, где маршрут проходит одно место дважды, — к части, ближайшей к тому месту, куда её поставил прошлый вызов. Если расстояние до маршрута всё растёт, игрок поехал другой дорогой, и новый маршрут от его места вернёт его обратно.

```pawn
native bool:A3D_GetRouteProgress(
    Route:routeid,
    Float:x,
    Float:y,
    Float:z,
    &Float:remaining,
    &Float:away = 0.0,
    &next = 0,
    &A3D_TURN:turn = A3D_TURN_NONE,
    &Float:turnDistance = 0.0
);
```

## Параметры

| Параметр | Описание | По умолчанию |
| --- | --- | --- |
| `Route:routeid` | Маршрут, по которому идут. |  |
| `Float:x` | Точка по оси X. |  |
| `Float:y` | Точка по оси Y. |  |
| `Float:z` | Точка по оси Z. |  |
| `&Float:remaining` | Сколько осталось до конца маршрута, в метрах. |  |
| `&Float:away` | Расстояние от точки до маршрута. | `0.0` |
| `&next` | Номер следующей точки маршрута. | `0` |
| `&A3D_TURN:turn` | Следующий поворот или `A3D_TURN_NONE`, если поворотов не осталось. | `A3D_TURN_NONE` |
| `&Float:turnDistance` | Расстояние до следующего поворота или до конца, если поворотов не осталось. | `0.0` |

## Возвращает

- `true`, если маршрут существует.
- `false`, если нет.

## Примечания

Это то, что GPS спрашивает примерно раз в секунду. `remaining` и следующий поворот — то, что читает игрок, а растущий `away` говорит, что он поехал другой дорогой. [A3D_ShowRouteForPlayer](A3D_ShowRouteForPlayer-ru) делает то же самое сама для маршрута, который показывает, и вызывает [A3D_OnRouteLeft](A3D_OnRouteLeft-ru) и [A3D_OnRouteArrived](A3D_OnRouteArrived-ru).

Поиск начинается вокруг той части маршрута, которую нашёл прошлый вызов, поэтому стоит несколько микросекунд при любой длине маршрута.

## Пример

Пишет следующий поворот в текстдрав игрока.

```pawn
stock UpdateDirections(playerid, Route:routeid, PlayerText:text) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:remaining,
        Float:away,
        next,
        A3D_TURN:turn,
        Float:turnDistance
    ;

    GetPlayerPos(playerid, x, y, z);
    A3D_GetRouteProgress(routeid, x, y, z, remaining, away, next, turn, turnDistance);

    if (turn == A3D_TURN_NONE) {
        PlayerTextDrawSetString(playerid, text, "Arrive in %i m", floatround(remaining));

        return;
    }

    PlayerTextDrawSetString(
        playerid,
        text,
        "Turn in %i m, %.1f km to go",
        floatround(turnDistance),
        remaining / 1000.0
    );
}
```

## См. также

- [A3D_GetRouteTurn](A3D_GetRouteTurn-ru): Читает поворот маршрута на перекрёстке, где сходится больше двух путей.
- [A3D_ShowRouteForPlayer](A3D_ShowRouteForPlayer-ru): Показывает маршрут на радаре и карте игрока линией, которая движется вместе с ним.
- [A3D_OnRouteLeft](A3D_OnRouteLeft-ru): Игрок сбился с показанного ему маршрута.
- [A3D_OnRouteArrived](A3D_OnRouteArrived-ru): Игрок добрался до конца показанного ему маршрута. Маршрут остаётся на карте, пока его не скроют или не удалят.
