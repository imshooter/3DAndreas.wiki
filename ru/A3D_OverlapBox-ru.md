[English](A3D_OverlapBox) | [Español](A3D_OverlapBox-es) | [Português](A3D_OverlapBox-pt-BR) | **Русский**

Находит всё, что пересекает коробка, — например, место, нужное транспорту или объекту.

```pawn
native A3D_OverlapBox(
    Float:sizeX,
    Float:sizeY,
    Float:sizeZ,
    Float:x,
    Float:y,
    Float:z,
    Float:rx,
    Float:ry,
    Float:rz,
    A3D_HIT:types[],
    hitids[],
    size = sizeof (hitids),
    worldid = -1,
    A3D_COLLIDE:flags = A3D_COLLIDE_ALL,
    interiorid = -1
);
```

## Параметры

| Параметр | Описание | По умолчанию |
| --- | --- | --- |
| `Float:sizeX` | Размер по оси X. |  |
| `Float:sizeY` | Размер по оси Y. |  |
| `Float:sizeZ` | Размер по оси Z. |  |
| `Float:x` | Центр по оси X. |  |
| `Float:y` | Центр по оси Y. |  |
| `Float:z` | Центр по оси Z. |  |
| `Float:rx` | Поворот по оси X. |  |
| `Float:ry` | Поворот по оси Y. |  |
| `Float:rz` | Поворот по оси Z. |  |
| `A3D_HIT:types[]` | Что представляет собой каждая найденная вещь. |  |
| `hitids[]` | Какая это вещь, как `hitid` в `A3D_RayCast`. |  |
| `size` | Вместимость каждого массива. | `sizeof (hitids)` |
| `worldid` | Виртуальный мир для поиска или `-1` для всех миров. | `-1` |
| `A3D_COLLIDE:flags` | Что можно найти. | `A3D_COLLIDE_ALL` |
| `interiorid` | Интерьер, к которому относится поиск, или `-1` для всех интерьеров. | `-1` |

## Возвращает

- Число записанных вещей.

## Примечания

Коробка центрируется на позиции и поворачивается, как объект. Коробка, стоящая на земле, пересекает её, поэтому поднимите её на несколько сантиметров или уберите `A3D_COLLIDE_MAP` из флагов, если земля не важна. Всё остальное — как в [A3D_OverlapSphere](A3D_OverlapSphere-ru).

## Пример

Проверяет, свободно ли парковочное место, прежде чем создать на нём транспорт.

```pawn
stock bool:IsSpaceFree(modelid, Float:x, Float:y, Float:z, Float:angle) {
    new
        Float:sizeX,
        Float:sizeY,
        Float:sizeZ,
        A3D_HIT:types[1],
        hitids[1]
    ;

    GetVehicleModelInfo(modelid, VEHICLE_MODEL_INFO_SIZE, sizeX, sizeY, sizeZ);

    return A3D_OverlapBox(
        sizeX,
        sizeY,
        sizeZ,

        x,
        y,
        z + 0.1,

        0.0,
        0.0,
        angle,

        types,
        hitids,

        .flags = A3D_COLLIDE_ALL & ~A3D_COLLIDE_MAP
    ) == 0;
}
```

## См. также

- [A3D_OverlapSphere](A3D_OverlapSphere-ru): Находит всё, что пересекает сфера.
- [A3D_OverlapModel](A3D_OverlapModel-ru): Находит всё, что пересекла бы модель в этой позиции, — например, перед тем как поставить объект.
- [A3D_IsModelColliding](A3D_IsModelColliding-ru): Коснулась бы чего-нибудь модель в этой позиции.
