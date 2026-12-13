[English](A3D_GetLookRotation) | [Español](A3D_GetLookRotation-es) | [Português](A3D_GetLookRotation-pt-BR) | **Русский**

Находит поворот, который разворачивает перед объекта, его ось Y, к точке, — например, для камеры или турели.

```pawn
native bool:A3D_GetLookRotation(
    Float:x,
    Float:y,
    Float:z,
    Float:targetX,
    Float:targetY,
    Float:targetZ,
    &Float:rx,
    &Float:ry,
    &Float:rz
);
```

## Параметры

| Параметр | Описание |
| --- | --- |
| `Float:x` | Позиция объекта по оси X. |
| `Float:y` | Позиция по оси Y. |
| `Float:z` | Позиция по оси Z. |
| `Float:targetX` | Точка, куда смотреть, по оси X. |
| `Float:targetY` | Точка по оси Y. |
| `Float:targetZ` | Точка по оси Z. |
| `&Float:rx` | Поворот по оси X. |
| `&Float:ry` | Поворот по оси Y. |
| `&Float:rz` | Поворот по оси Z. |

## Возвращает

- `true`, если поворот записан.
- `false`, если обе точки совпадают.

## Примечания

Перед объекта — это его ось Y, куда он смотрит без поворота. Результат наклоняет перед вверх или вниз к точке, а затем поворачивает его по курсу на точку, без крена, — так поворачивается камера на подставке.

## Пример

Камера наблюдения, которая следит за игроком.

```pawn
forward @Camera_Follow(objectid, playerid);
public @Camera_Follow(objectid, playerid) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:cameraX,
        Float:cameraY,
        Float:cameraZ,
        Float:rx,
        Float:ry,
        Float:rz
    ;

    GetPlayerPos(playerid, x, y, z);
    GetObjectPos(objectid, cameraX, cameraY, cameraZ);

    if (A3D_GetLookRotation(cameraX, cameraY, cameraZ, x, y, z, rx, ry, rz)) {
        SetObjectRot(objectid, rx, ry, rz);
    }

    return 1;
}
```

## См. также

- [A3D_GetSurfaceRotation](A3D_GetSurfaceRotation-ru): Находит поворот, который ставит объект на поверхность, — например, ящик на склон.
- [A3D_GetOffsetRotation](A3D_GetOffsetRotation-ru): Находит поворот в мире того, что повёрнуто относительно объекта, — например, объекта, прикреплённого к другому.
