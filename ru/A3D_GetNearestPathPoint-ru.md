[English](A3D_GetNearestPathPoint) | [Español](A3D_GetNearestPathPoint-es) | [Português](A3D_GetNearestPathPoint-pt-BR) | **Русский**

Находит ближайшую точку пути, которым может пользоваться маршрут, и направление пути в ней.

На улице с односторонним движением угол указывает по ходу движения, так что транспорт встаёт на дорогу лицом в нужную сторону.

```pawn
native bool:A3D_GetNearestPathPoint(
    Float:x,
    Float:y,
    Float:z,
    &Float:pathX,
    &Float:pathY,
    &Float:pathZ,
    &Float:angle = 0.0,
    A3D_ROUTE:type = A3D_ROUTE_FASTEST,
    Float:reach = 100.0
);
```

## Параметры

| Параметр | Описание | По умолчанию |
| --- | --- | --- |
| `Float:x` | Точка по оси X. |  |
| `Float:y` | Точка по оси Y. |  |
| `Float:z` | Точка по оси Z. |  |
| `&Float:pathX` | Точка пути по оси X. |  |
| `&Float:pathY` | Точка пути по оси Y. |  |
| `&Float:pathZ` | Точка пути по оси Z. |  |
| `&Float:angle` | Направление пути в том виде, как его принимает `SetVehicleZAngle`. | `0.0` |
| `A3D_ROUTE:type` | Какие пути учитываются. | `A3D_ROUTE_FASTEST` |
| `Float:reach` | Как далеко искать, в метрах. | `100.0` |

## Возвращает

- `true`, если путь в пределах досягаемости.
- `false`, если нет.

## Примечания

Точка лежит на линии пути, которая проходит по середине дороги. На улице с односторонним движением `angle` указывает по ходу движения, а на дороге с двусторонним — в одну из двух сторон. `A3D_ROUTE_TRAFFIC` находит только дороги, по которым ездит трафик игры, и не даёт созданному транспорту оказаться в переулке или на парковке.

## Пример

Ставит транспорт на ближайшую дорогу по ходу движения.

```pawn
stock SpawnOnRoad(modelid, Float:x, Float:y, Float:z) {
    new
        Float:roadX,
        Float:roadY,
        Float:roadZ,
        Float:angle
    ;

    if (!A3D_GetNearestPathPoint(x, y, z, roadX, roadY, roadZ, angle, A3D_ROUTE_TRAFFIC)) {
        return INVALID_VEHICLE_ID;
    }

    return CreateVehicle(modelid, roadX, roadY, roadZ + 1.0, angle, -1, -1, 600);
}
```

## См. также

- [A3D_FindRoute](A3D_FindRoute-ru): Находит лучший маршрут между двумя точками по путям игры.
- [A3D_GetNearestWalkPoint](A3D_GetNearestWalkPoint-ru): Находит ближайшую точку навигационной сетки, где может стоять пешеход.
