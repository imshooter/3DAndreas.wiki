[English](A3D_GetPositionOffset) | [Español](A3D_GetPositionOffset-es) | [Português](A3D_GetPositionOffset-pt-BR) | **Русский**

Находит, где точка мира находится относительно объекта, — обратное к `A3D_GetOffsetPosition`.

```pawn
native bool:A3D_GetPositionOffset(
    Float:x,
    Float:y,
    Float:z,
    Float:rx,
    Float:ry,
    Float:rz,
    Float:worldX,
    Float:worldY,
    Float:worldZ,
    &Float:offsetX,
    &Float:offsetY,
    &Float:offsetZ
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
| `Float:worldX` | Точка мира по оси X. |
| `Float:worldY` | Точка по оси Y. |
| `Float:worldZ` | Точка по оси Z. |
| `&Float:offsetX` | Смещение вдоль оси X объекта. |
| `&Float:offsetY` | Смещение вдоль его оси Y. |
| `&Float:offsetZ` | Смещение вдоль его оси Z. |

## Возвращает

- `true`, если смещение записано.

## Примечания

Обратное к [A3D_GetOffsetPosition](A3D_GetOffsetPosition-ru): где точка мира лежит вдоль осей объекта.

## Пример

Проверяет, стоит ли игрок перед банкоматом лицом к экрану.

```pawn
stock bool:IsAtCashMachine(playerid, Float:x, Float:y, Float:z, Float:angle) {
    new
        Float:playerX,
        Float:playerY,
        Float:playerZ,
        Float:offsetX,
        Float:offsetY,
        Float:offsetZ
    ;

    GetPlayerPos(playerid, playerX, playerY, playerZ);
    A3D_GetPositionOffset(
        x,
        y,
        z,

        0.0,
        0.0,
        angle,

        playerX,
        playerY,
        playerZ,

        offsetX,
        offsetY,
        offsetZ
    );

    return offsetY > 0.3 && offsetY < 1.5 && floatabs(offsetX) < 0.5;
}
```

## См. также

- [A3D_GetOffsetPosition](A3D_GetOffsetPosition-ru): Находит, где в мире находится точка, заданная относительно объекта, — например, место на столе или конец пандуса.
- [A3D_GetVehiclePositionOffset](A3D_GetVehiclePositionOffset-ru): Находит, где точка мира находится относительно транспорта, — например, стоит ли игрок за ним.
