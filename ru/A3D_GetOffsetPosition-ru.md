[English](A3D_GetOffsetPosition) | [Español](A3D_GetOffsetPosition-es) | [Português](A3D_GetOffsetPosition-pt-BR) | **Русский**

Находит, где в мире находится точка, заданная относительно объекта, — например, место на столе или конец пандуса.

Смещение идёт по осям объекта, которые поворачиваются вместе с ним.

```pawn
native bool:A3D_GetOffsetPosition(
    Float:x,
    Float:y,
    Float:z,
    Float:rx,
    Float:ry,
    Float:rz,
    Float:offsetX,
    Float:offsetY,
    Float:offsetZ,
    &Float:worldX,
    &Float:worldY,
    &Float:worldZ
);
```

## Параметры

| Параметр | Описание |
| --- | --- |
| `Float:x` | Позиция объекта по оси X. |
| `Float:y` | Позиция по оси Y. |
| `Float:z` | Позиция по оси Z. |
| `Float:rx` | Поворот объекта по оси X. |
| `Float:ry` | Поворот по оси Y. |
| `Float:rz` | Поворот по оси Z. |
| `Float:offsetX` | Смещение вдоль оси X объекта. |
| `Float:offsetY` | Смещение вдоль его оси Y. |
| `Float:offsetZ` | Смещение вдоль его оси Z. |
| `&Float:worldX` | Точка в мире по оси X. |
| `&Float:worldY` | Точка по оси Y. |
| `&Float:worldZ` | Точка по оси Z. |

## Возвращает

- `true`, если точка записана.

## Примечания

Смещение задаётся вдоль осей объекта, которые поворачиваются вместе с ним: X — вправо от него, Y — вперёд, Z — вверх, как у объекта без поворота. Результат — место в мире, то же самое, которое `AttachObjectToObject` использовал бы для этого смещения.

## Пример

Расставляет четыре стула вокруг стола, как бы стол ни был повёрнут.

```pawn
stock SeatChairs(Float:x, Float:y, Float:z, Float:angle) {
    static const Float:gSeats[4][2] = {
        { 0.0, 1.0 },
        { 0.0, -1.0 },
        { 1.0, 0.0 },
        { -1.0, 0.0 }
    };

    new
        Float:seatX,
        Float:seatY,
        Float:seatZ
    ;

    for (new i; i != sizeof (gSeats); ++i) {
        A3D_GetOffsetPosition(
            x,
            y,
            z,

            0.0,
            0.0,
            angle,
            gSeats[i][0],
            gSeats[i][1],
            0.0,

            seatX,
            seatY,
            seatZ
        );
        CreateObject(1720, seatX, seatY, seatZ, 0.0, 0.0, angle);
    }
}
```

## См. также

- [A3D_GetPositionOffset](A3D_GetPositionOffset-ru): Находит, где точка мира находится относительно объекта, — обратное к `A3D_GetOffsetPosition`.
- [A3D_GetOffsetRotation](A3D_GetOffsetRotation-ru): Находит поворот в мире того, что повёрнуто относительно объекта, — например, объекта, прикреплённого к другому.
- [A3D_GetVehicleOffsetPosition](A3D_GetVehicleOffsetPosition-ru): Находит, где в мире находится точка, заданная относительно транспорта, с учётом того, как он сейчас стоит и наклонён.
