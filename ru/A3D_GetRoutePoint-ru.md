[English](A3D_GetRoutePoint) | [Español](A3D_GetRoutePoint-es) | [Português](A3D_GetRoutePoint-pt-BR) | **Русский**

Читает точку маршрута.

```pawn
native bool:A3D_GetRoutePoint(Route:routeid, index, &Float:x, &Float:y, &Float:z);
```

## Параметры

| Параметр | Описание |
| --- | --- |
| `Route:routeid` | Маршрут, который нужно прочитать. |
| `index` | Номер точки, начиная с `0`. |
| `&Float:x` | Точка по оси X. |
| `&Float:y` | Точка по оси Y. |
| `&Float:z` | Точка по оси Z. |

## Возвращает

- `true`, если точка прочитана.
- `false`, если нет маршрута или точки.

## Примечания

Первая точка — там, где начало подходит к путям, последняя — там, где к ним подходит конец. У пешего маршрута по [навигационной сетке](Navigation-Mesh-ru) это сами начало и конец, поставленные на землю. Высота — это высота путей игры, близкая к земле.

## Пример

Ставит гоночный чекпоинт на точку маршрута, указывающий на следующую.

```pawn
stock bool:ShowCheckpoint(playerid, Route:routeid, index) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:nextX,
        Float:nextY,
        Float:nextZ
    ;

    if (!A3D_GetRoutePoint(routeid, index, x, y, z)) {
        return false;
    }

    if (!A3D_GetRoutePoint(routeid, index + 1, nextX, nextY, nextZ)) {
        SetPlayerRaceCheckpoint(playerid, CP_TYPE_GROUND_FINISH, x, y, z, x, y, z, 8.0);

        return true;
    }

    SetPlayerRaceCheckpoint(playerid, CP_TYPE_GROUND_NORMAL, x, y, z, nextX, nextY, nextZ, 8.0);

    return true;
}
```

## См. также

- [A3D_GetRoutePointCount](A3D_GetRoutePointCount-ru): Число точек маршрута от начала до конца.
- [A3D_GetRoutePoints](A3D_GetRoutePoints-ru): Копирует точки маршрута в три массива.
- [A3D_GetRouteProgress](A3D_GetRouteProgress-ru): Находит, где точка находится на маршруте: сколько осталось, как далеко она от маршрута и какой следующий поворот.
