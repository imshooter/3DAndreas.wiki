[English](A3D_GetVehicleOffsetPosition) | [Español](A3D_GetVehicleOffsetPosition-es) | [Português](A3D_GetVehicleOffsetPosition-pt-BR) | **Русский**

Находит, где в мире находится точка, заданная относительно транспорта, с учётом того, как он сейчас стоит и наклонён.

X направлена вправо от транспорта, Y — вперёд, Z — вверх.

```pawn
native bool:A3D_GetVehicleOffsetPosition(
    vehicleid,
    Float:offsetX,
    Float:offsetY,
    Float:offsetZ,
    &Float:x,
    &Float:y,
    &Float:z
);
```

## Параметры

| Параметр | Описание |
| --- | --- |
| `vehicleid` | Транспорт, к которому относится смещение. |
| `Float:offsetX` | Смещение вдоль оси X транспорта. |
| `Float:offsetY` | Смещение вдоль его оси Y. |
| `Float:offsetZ` | Смещение вдоль его оси Z. |
| `&Float:x` | Точка в мире по оси X. |
| `&Float:y` | Точка по оси Y. |
| `&Float:z` | Точка по оси Z. |

## Возвращает

- `true`, если точка записана.
- `false`, если такого транспорта нет.

## Примечания

Транспорт берётся там, где его сейчас знает сервер, со всем его поворотом, поэтому смещение следует за транспортом на склонах и при опрокидывании. X направлена вправо от транспорта, Y — вперёд, Z — вверх, от центра модели.

## Пример

Роняет ящик в полуметре за багажником транспорта.

```pawn
stock DropBehind(vehicleid) {
    new
        Float:sizeX,
        Float:sizeY,
        Float:sizeZ,
        Float:x,
        Float:y,
        Float:z
    ;

    GetVehicleModelInfo(GetVehicleModel(vehicleid), VEHICLE_MODEL_INFO_SIZE, sizeX, sizeY, sizeZ);

    if (!A3D_GetVehicleOffsetPosition(vehicleid, 0.0, -sizeY / 2.0 - 0.5, 0.0, x, y, z)) {
        return;
    }

    A3D_CreateObject(1271, x, y, z, 0.0, 0.0, 0.0, 20.0);
}
```

## См. также

- [A3D_GetVehiclePositionOffset](A3D_GetVehiclePositionOffset-ru): Находит, где точка мира находится относительно транспорта, — например, стоит ли игрок за ним.
- [A3D_GetVehiclePartPosition](A3D_GetVehiclePartPosition-ru): Находит, где в мире находится часть транспорта, — например, багажник, чтобы игрок его открыл, или крышка бензобака для заправки.
- [A3D_GetOffsetPosition](A3D_GetOffsetPosition-ru): Находит, где в мире находится точка, заданная относительно объекта, — например, место на столе или конец пандуса.
