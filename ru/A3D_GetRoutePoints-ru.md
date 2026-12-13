[English](A3D_GetRoutePoints) | [Español](A3D_GetRoutePoints-es) | [Português](A3D_GetRoutePoints-pt-BR) | **Русский**

Копирует точки маршрута в три массива.

```pawn
native A3D_GetRoutePoints(
    Route:routeid,
    Float:x[],
    Float:y[],
    Float:z[],
    start = 0,
    size = sizeof (x)
);
```

## Параметры

| Параметр | Описание | По умолчанию |
| --- | --- | --- |
| `Route:routeid` | Маршрут, который нужно прочитать. |  |
| `Float:x[]` | Точки по оси X. |  |
| `Float:y[]` | Точки по оси Y. |  |
| `Float:z[]` | Точки по оси Z. |  |
| `start` | Номер первой точки для копирования. | `0` |
| `size` | Вместимость каждого массива. | `sizeof (x)` |

## Возвращает

- Число скопированных точек.

## Примечания

Один вызов копирует столько точек, сколько помещается, — это быстрее, чем вызов на каждую точку длинного маршрута. `start` и `size` позволяют копировать маршрут по частям.

## Пример

Расставляет дорожные конусы вдоль маршрута.

```pawn
stock LineWithCones(Route:routeid) {
    new
        Float:x[256],
        Float:y[256],
        Float:z[256],
        count = A3D_GetRoutePoints(routeid, x, y, z)
    ;

    for (new index; index < count; index += 8) {
        CreateObject(1238, x[index], y[index], z[index], 0.0, 0.0, 0.0);
    }
}
```

## См. также

- [A3D_GetRoutePoint](A3D_GetRoutePoint-ru): Читает точку маршрута.
- [A3D_GetRoutePointCount](A3D_GetRoutePointCount-ru): Число точек маршрута от начала до конца.
