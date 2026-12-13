[English](A3D_GetVehiclePositionOffset) | [Español](A3D_GetVehiclePositionOffset-es) | [Português](A3D_GetVehiclePositionOffset-pt-BR) | **Русский**

Находит, где точка мира находится относительно транспорта, — например, стоит ли игрок за ним.

```pawn
native bool:A3D_GetVehiclePositionOffset(
    vehicleid,
    Float:x,
    Float:y,
    Float:z,
    &Float:offsetX,
    &Float:offsetY,
    &Float:offsetZ
);
```

## Параметры

| Параметр | Описание |
| --- | --- |
| `vehicleid` | Транспорт, от которого измерять. |
| `Float:x` | Точка мира по оси X. |
| `Float:y` | Точка по оси Y. |
| `Float:z` | Точка по оси Z. |
| `&Float:offsetX` | Смещение вдоль оси X транспорта, положительное — вправо от него. |
| `&Float:offsetY` | Смещение вдоль его оси Y, положительное — вперёд. |
| `&Float:offsetZ` | Смещение вдоль его оси Z, положительное — вверх. |

## Возвращает

- `true`, если смещение записано.
- `false`, если такого транспорта нет.

## Примечания

Обратное к [A3D_GetVehicleOffsetPosition](A3D_GetVehicleOffsetPosition-ru). Знак каждой части показывает сторону: отрицательная Y — позади центра, отрицательная X — слева.

## Пример

Проверяет, стоит ли игрок за транспортом рядом с ним.

```pawn
stock bool:IsBehindVehicle(playerid, vehicleid) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:offsetX,
        Float:offsetY,
        Float:offsetZ,
        Float:sizeX,
        Float:sizeY,
        Float:sizeZ
    ;

    GetPlayerPos(playerid, x, y, z);

    if (!A3D_GetVehiclePositionOffset(vehicleid, x, y, z, offsetX, offsetY, offsetZ)) {
        return false;
    }

    GetVehicleModelInfo(GetVehicleModel(vehicleid), VEHICLE_MODEL_INFO_SIZE, sizeX, sizeY, sizeZ);

    return offsetY < -sizeY / 2.0
        && offsetY > -sizeY / 2.0 - 1.5
        && floatabs(offsetX) < sizeX / 2.0;
}
```

## См. также

- [A3D_GetVehicleOffsetPosition](A3D_GetVehicleOffsetPosition-ru): Находит, где в мире находится точка, заданная относительно транспорта, с учётом того, как он сейчас стоит и наклонён.
- [A3D_GetPositionOffset](A3D_GetPositionOffset-ru): Находит, где точка мира находится относительно объекта, — обратное к `A3D_GetOffsetPosition`.
