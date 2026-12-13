[English](A3D_MeasureRoute) | [Español](A3D_MeasureRoute-es) | [Português](A3D_MeasureRoute-pt-BR) | **Русский**

Измеряет лучший маршрут между двумя точками, не сохраняя его, — это быстрее, чем находить его.

```pawn
native bool:A3D_MeasureRoute(
    Float:fromX,
    Float:fromY,
    Float:fromZ,
    Float:toX,
    Float:toY,
    Float:toZ,
    &Float:length,
    &Float:time,
    A3D_ROUTE:type = A3D_ROUTE_FASTEST,
    Float:heading = -1.0,
    Float:reach = 300.0
);
```

## Параметры

| Параметр | Описание | По умолчанию |
| --- | --- | --- |
| `Float:fromX` | Начало по оси X. |  |
| `Float:fromY` | Начало по оси Y. |  |
| `Float:fromZ` | Начало по оси Z. |  |
| `Float:toX` | Конец по оси X. |  |
| `Float:toY` | Конец по оси Y. |  |
| `Float:toZ` | Конец по оси Z. |  |
| `&Float:length` | Длина маршрута в метрах. |  |
| `&Float:time` | Время маршрута в секундах. |  |
| `A3D_ROUTE:type` | Как маршрут взвешивает пути. | `A3D_ROUTE_FASTEST` |
| `Float:heading` | Направление транспорта на старте или `-1.0`, если его нет. | `-1.0` |
| `Float:reach` | Как далеко от каждого конца искать путь, в метрах. | `300.0` |

## Возвращает

- `true`, если маршрут найден.
- `false`, если в пределах досягаемости нет пути или концы не связаны.

## Примечания

Находит маршрут так же, как [A3D_FindRoute](A3D_FindRoute-ru), но не хранит точки, поэтому работает примерно втрое быстрее. Подходит для цен, рейтингов и проверок, которым нужно только число.

## Пример

Сообщает цену и время поездки на такси до её начала.

```pawn
stock QuoteFare(playerid, Float:x, Float:y, Float:z) {
    new
        Float:fromX,
        Float:fromY,
        Float:fromZ,
        Float:length,
        Float:time
    ;

    GetPlayerPos(playerid, fromX, fromY, fromZ);

    if (!A3D_MeasureRoute(fromX, fromY, fromZ, x, y, z, length, time)) {
        SendClientMessage(playerid, -1, "No road leads there.");

        return;
    }

    SendClientMessage(
        playerid,
        -1,
        "The ride costs $%i and takes about %i minutes.",
        50 + floatround(length / 20.0),
        floatround(time / 60.0, floatround_ceil)
    );
}
```

## См. также

- [A3D_FindRoute](A3D_FindRoute-ru): Находит лучший маршрут между двумя точками по путям игры.
- [A3D_FindNearestByRoute](A3D_FindNearestByRoute-ru): Находит, до какой из нескольких точек лучший маршрут из точки доходит раньше, — например, ближайшую больницу по дороге, а не по прямой.
- [A3D_GetRouteLength](A3D_GetRouteLength-ru): Длина маршрута в метрах.
