[English](A3D_FindNearestByRoute) | [Español](A3D_FindNearestByRoute-es) | [Português](A3D_FindNearestByRoute-pt-BR) | **Русский**

Находит, до какой из нескольких точек лучший маршрут из точки доходит раньше, — например, ближайшую больницу по дороге, а не по прямой.

Все точки взвешиваются за один поиск, который занимает примерно столько же, сколько несколько маршрутов.

```pawn
native A3D_FindNearestByRoute(
    Float:x,
    Float:y,
    Float:z,
    const Float:targetX[],
    const Float:targetY[],
    const Float:targetZ[],
    count = sizeof (targetX),
    A3D_ROUTE:type = A3D_ROUTE_FASTEST,
    Float:heading = -1.0,
    Float:reach = 300.0
);
```

## Параметры

| Параметр | Описание | По умолчанию |
| --- | --- | --- |
| `Float:x` | Начало по оси X. |  |
| `Float:y` | Начало по оси Y. |  |
| `Float:z` | Начало по оси Z. |  |
| `const Float:targetX[]` | Точки по оси X. |  |
| `const Float:targetY[]` | Точки по оси Y. |  |
| `const Float:targetZ[]` | Точки по оси Z. |  |
| `count` | Число точек. | `sizeof (targetX)` |
| `A3D_ROUTE:type` | Как маршруты взвешивают пути. | `A3D_ROUTE_FASTEST` |
| `Float:heading` | Направление транспорта на старте или `-1.0`, если его нет. | `-1.0` |
| `Float:reach` | Как далеко от каждой точки искать путь, в метрах. | `300.0` |

## Возвращает

- Номер точки, до которой маршрут доходит первым.
- `-1`, если ни до одной не добраться.

## Примечания

Ближайшее место по прямой часто не ближайшее по дороге. За рекой, шоссе или холмом дорога может делать большой крюк. Один поиск взвешивает все места сразу — примерно за время нескольких маршрутов, гораздо быстрее, чем измерять каждое место.

Каждое место привязывается к ближайшей дороге в пределах `reach`. Место без дороги в этих пределах исключается.

## Пример

Находит ближайшую к точке больницу по дороге.

```pawn
static const Float:gHospitals[][3] = {
    { 1172.0, -1323.0, 15.4 },
    { 2034.0, -1405.0, 17.2 },
    { -2655.0, 639.0, 14.5 },
    { 1607.0, 1818.0, 10.8 }
};

stock NearestHospital(Float:x, Float:y, Float:z) {
    new
        Float:hospitalX[sizeof (gHospitals)],
        Float:hospitalY[sizeof (gHospitals)],
        Float:hospitalZ[sizeof (gHospitals)]
    ;

    for (new index; index != sizeof (gHospitals); ++index) {
        hospitalX[index] = gHospitals[index][0];
        hospitalY[index] = gHospitals[index][1];
        hospitalZ[index] = gHospitals[index][2];
    }

    return A3D_FindNearestByRoute(x, y, z, hospitalX, hospitalY, hospitalZ);
}
```

## См. также

- [A3D_MeasureRoute](A3D_MeasureRoute-ru): Измеряет лучший маршрут между двумя точками, не сохраняя его, — это быстрее, чем находить его.
- [A3D_FindRoute](A3D_FindRoute-ru): Находит лучший маршрут между двумя точками по путям игры.
