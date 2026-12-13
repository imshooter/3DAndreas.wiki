[English](A3D_CreateBox) | [Español](A3D_CreateBox-es) | [Português](A3D_CreateBox-pt-BR) | **Русский**

Создаёт подвижный физический объект в форме коробки.

```pawn
native Physic:A3D_CreateBox(
    modelid,
    Float:sizeX,
    Float:sizeY,
    Float:sizeZ,
    Float:x,
    Float:y,
    Float:z,
    Float:rx = 0.0,
    Float:ry = 0.0,
    Float:rz = 0.0,
    Float:mass = 1.0,
    worldid = -1,
    interiorid = -1
);
```

## Параметры

| Параметр | Описание | По умолчанию |
| --- | --- | --- |
| `modelid` | Отображаемая модель или `-1`, если без модели. |  |
| `Float:sizeX` | Размер по оси X. |  |
| `Float:sizeY` | Размер по оси Y. |  |
| `Float:sizeZ` | Размер по оси Z. |  |
| `Float:x` | Позиция по оси X. |  |
| `Float:y` | Позиция по оси Y. |  |
| `Float:z` | Позиция по оси Z. |  |
| `Float:rx` | Поворот по оси X. | `0.0` |
| `Float:ry` | Поворот по оси Y. | `0.0` |
| `Float:rz` | Поворот по оси Z. | `0.0` |
| `Float:mass` | Масса в килограммах. | `1.0` |
| `worldid` | Виртуальный мир, в котором он сталкивается, или `-1` для всех миров. | `-1` |
| `interiorid` | Интерьер, к которому он относится, или `-1` для всех интерьеров. | `-1` |

## Возвращает

- Физический объект.
- `INVALID_PHYSIC_ID`, если размер не положительный или мир заполнен.

## Примечания

Размеры — это полные длины вдоль осей коробки, а не половины. Коробка центрируется на позиции, тогда как модель рисуется вокруг своего начала координат. Модель, коллизия которой не отцентрована по началу координат (например, с началом внизу), лучше подходит для [A3D_CreateObject](A3D_CreateObject-ru).

Коробка дешевле объекта в форме модели и так же скользит и опрокидывается. Поверхность коробки — `0`. Всё остальное — как в [A3D_CreateObject](A3D_CreateObject-ru).

## Пример

Создаёт коробку размером с модель по коробке, которую задаёт ей игра.

```pawn
stock Physic:CreateModelBox(modelid, Float:x, Float:y, Float:z, Float:angle, Float:mass) {
    new
        Float:minX,
        Float:minY,
        Float:minZ,
        Float:maxX,
        Float:maxY,
        Float:maxZ
    ;

    if (!A3D_GetModelBoundingBox(modelid, minX, minY, minZ, maxX, maxY, maxZ)) {
        return INVALID_PHYSIC_ID;
    }

    return A3D_CreateBox(
        modelid,

        maxX - minX,
        maxY - minY,
        maxZ - minZ,

        x,
        y,
        z,

        0.0,
        0.0,
        angle,
        mass
    );
}
```

## См. также

- [A3D_CreateObject](A3D_CreateObject-ru): Создаёт подвижный физический объект в форме коллизии модели или такой, как модель описана в `models.json`.
- [A3D_CreateSphere](A3D_CreateSphere-ru): Создаёт подвижный физический объект в форме сферы.
- [A3D_GetModelBoundingBox](A3D_GetModelBoundingBox-ru): Находит коробку, в которую помещается модель, вокруг её позиции.
- [A3D_CreateStaticBox](A3D_CreateStaticBox-ru): Создаёт невидимую коробку, которая никогда не движется, — например, стену или пол.
