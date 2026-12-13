[English](A3D_GetModelBoundingBox) | [Español](A3D_GetModelBoundingBox-es) | [Português](A3D_GetModelBoundingBox-pt-BR) | **Русский**

Находит коробку, в которую помещается модель, вокруг её позиции.

У моделей без коллизии, например у растений, всё равно есть коробка, которую им задаёт игра.

```pawn
native bool:A3D_GetModelBoundingBox(
    modelid,
    &Float:minX,
    &Float:minY,
    &Float:minZ,
    &Float:maxX,
    &Float:maxY,
    &Float:maxZ,
    Float:rx = 0.0,
    Float:ry = 0.0,
    Float:rz = 0.0
);
```

## Параметры

| Параметр | Описание |
| --- | --- |
| `modelid` | Модель, которую нужно прочитать. |
| `&Float:minX` | Нижний угол по оси X. |
| `&Float:minY` | Нижний угол по оси Y. |
| `&Float:minZ` | Нижний угол по оси Z. |
| `&Float:maxX` | Верхний угол по оси X. |
| `&Float:maxY` | Верхний угол по оси Y. |
| `&Float:maxZ` | Верхний угол по оси Z. |
| `Float:rx` | Поворот модели по оси X. По умолчанию `0.0`. |
| `Float:ry` | Поворот модели по оси Y. По умолчанию `0.0`. |
| `Float:rz` | Поворот модели по оси Z. По умолчанию `0.0`. |

## Возвращает

- `true`, если коробка записана.
- `false`, если база не знает модель или поворот не конечен.

## Примечания

Углы — это смещения от начала координат модели, как если бы она стояла в `0.0`, `0.0`, `0.0`. С поворотом это коробка, в которую помещается повёрнутая коробка модели, — место, которое модель занимает как объект с этим поворотом. `minZ` показывает, насколько модель уходит ниже начала координат, — это то, что нужно скрипту, чтобы поставить её на землю.

База знает все модели игры и модели, которые добавляет SA-MP. У моделей без коллизии, например у большинства растений, всё равно есть коробка, которую им задаёт игра.

## Пример

Ставит модель поверх другой такой же.

```pawn
stock StackModel(modelid, Float:x, Float:y, Float:z) {
    new
        Float:minX,
        Float:minY,
        Float:minZ,
        Float:maxX,
        Float:maxY,
        Float:maxZ
    ;

    if (!A3D_GetModelBoundingBox(modelid, minX, minY, minZ, maxX, maxY, maxZ)) {
        return INVALID_OBJECT_ID;
    }

    return CreateObject(modelid, x, y, z + maxZ - minZ, 0.0, 0.0, 0.0);
}
```

## См. также

- [A3D_GetModelBoundingSphere](A3D_GetModelBoundingSphere-ru): Находит сферу, в которую помещается модель, вокруг её позиции.
- [A3D_CreateBox](A3D_CreateBox-ru): Создаёт подвижный физический объект в форме коробки.
- [A3D_FindGround](A3D_FindGround-ru): Находит землю под точкой.
