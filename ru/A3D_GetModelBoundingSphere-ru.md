[English](A3D_GetModelBoundingSphere) | [Español](A3D_GetModelBoundingSphere-es) | [Português](A3D_GetModelBoundingSphere-pt-BR) | **Русский**

Находит сферу, в которую помещается модель, вокруг её позиции.

```pawn
native bool:A3D_GetModelBoundingSphere(modelid, &Float:x, &Float:y, &Float:z, &Float:radius);
```

## Параметры

| Параметр | Описание |
| --- | --- |
| `modelid` | Модель, которую нужно прочитать. |
| `&Float:x` | Центр по оси X. |
| `&Float:y` | Центр по оси Y. |
| `&Float:z` | Центр по оси Z. |
| `&Float:radius` | Радиус сферы. |

## Возвращает

- `true`, если сфера записана.
- `false`, если база не знает модель.

## Примечания

Центр — это смещение от начала координат модели, как в [A3D_GetModelBoundingBox](A3D_GetModelBoundingBox-ru). Сфера вмещает всю модель, поэтому для круглой модели её радиус подходит для [A3D_CreateSphere](A3D_CreateSphere-ru).

## Пример

```pawn
stock Physic:CreateModelSphere(modelid, Float:x, Float:y, Float:z, Float:mass) {
    new
        Float:centreX,
        Float:centreY,
        Float:centreZ,
        Float:radius
    ;

    if (!A3D_GetModelBoundingSphere(modelid, centreX, centreY, centreZ, radius)) {
        return INVALID_PHYSIC_ID;
    }

    return A3D_CreateSphere(modelid, radius, x, y, z, mass);
}
```

## См. также

- [A3D_GetModelBoundingBox](A3D_GetModelBoundingBox-ru): Находит коробку, в которую помещается модель, вокруг её позиции.
- [A3D_CreateSphere](A3D_CreateSphere-ru): Создаёт подвижный физический объект в форме сферы.
