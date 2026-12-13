[English](A3D_GetRoutePointCount) | [Español](A3D_GetRoutePointCount-es) | [Português](A3D_GetRoutePointCount-pt-BR) | **Русский**

Число точек маршрута от начала до конца.

```pawn
native A3D_GetRoutePointCount(Route:routeid);
```

## Параметры

| Параметр | Описание |
| --- | --- |
| `Route:routeid` | Маршрут, который нужно прочитать. |

## Возвращает

- Число точек.
- `0`, если маршрута нет.

## Примечания

У маршрута есть точка в каждом узле путей, по которым он идёт, плюс по одной в начале и в конце. На дорогах узлы стоят примерно в пятнадцати метрах друг от друга, на поворотах — чаще, поэтому у маршрута через всю карту несколько сотен точек.

## Пример

```pawn
stock PrintRoute(Route:routeid) {
    new
        Float:x,
        Float:y,
        Float:z
    ;

    for (new index, count = A3D_GetRoutePointCount(routeid); index != count; ++index) {
        A3D_GetRoutePoint(routeid, index, x, y, z);
        printf("%i: %.1f %.1f %.1f", index, x, y, z);
    }
}
```

## См. также

- [A3D_GetRoutePoint](A3D_GetRoutePoint-ru): Читает точку маршрута.
- [A3D_GetRoutePoints](A3D_GetRoutePoints-ru): Копирует точки маршрута в три массива.
