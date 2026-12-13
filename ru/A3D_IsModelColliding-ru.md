[English](A3D_IsModelColliding) | [Español](A3D_IsModelColliding-es) | [Português](A3D_IsModelColliding-pt-BR) | **Русский**

Коснулась бы чего-нибудь модель в этой позиции.

Останавливается на первом найденном, поэтому дешевле `A3D_OverlapModel`. Модель считается той формой, с которой она движется, как в `A3D_OverlapModel`.

```pawn
native bool:A3D_IsModelColliding(
    modelid,
    Float:x,
    Float:y,
    Float:z,
    Float:rx = 0.0,
    Float:ry = 0.0,
    Float:rz = 0.0,
    worldid = -1,
    A3D_COLLIDE:flags = A3D_COLLIDE_ALL,
    interiorid = -1
);
```

## Параметры

| Параметр | Описание | По умолчанию |
| --- | --- | --- |
| `modelid` | Модель, которую нужно поставить. |  |
| `Float:x` | Позиция по оси X. |  |
| `Float:y` | Позиция по оси Y. |  |
| `Float:z` | Позиция по оси Z. |  |
| `Float:rx` | Поворот по оси X. | `0.0` |
| `Float:ry` | Поворот по оси Y. | `0.0` |
| `Float:rz` | Поворот по оси Z. | `0.0` |
| `worldid` | Виртуальный мир для поиска или `-1` для всех миров. | `-1` |
| `A3D_COLLIDE:flags` | Чего можно касаться. | `A3D_COLLIDE_ALL` |
| `interiorid` | Интерьер, к которому относится проверка, или `-1` для всех интерьеров. | `-1` |

## Возвращает

- `true`, если она бы чего-то коснулась.
- `false`, если место свободно или у модели нет ни коллизии, ни формы в `models.json`.

## Примечания

Модель считается своей выпуклой оболочкой, как в [A3D_OverlapModel](A3D_OverlapModel-ru). Модель, лежащая на земле, касается её, поэтому поднимите её на несколько сантиметров или уберите `A3D_COLLIDE_MAP` из флагов.

Ответ приходит на первом найденном, поэтому это дешёвая проверка перед тем, как что-то поставить. Проверка стоит около двух микросекунд.

## Пример

Не даёт поставить мебель внутрь другой мебели или транспорта.

```pawn
stock bool:CanPlaceFurniture(modelid, Float:x, Float:y, Float:z, Float:angle, worldid) {
    return !A3D_IsModelColliding(
        modelid,

        x,
        y,
        z + 0.02,

        0.0,
        0.0,
        angle,

        worldid,
        A3D_COLLIDE_STATIC | A3D_COLLIDE_VEHICLES | A3D_COLLIDE_OBJECTS
    );
}
```

## См. также

- [A3D_OverlapModel](A3D_OverlapModel-ru): Находит всё, что пересекла бы модель в этой позиции, — например, перед тем как поставить объект.
- [A3D_FindRandomPoint](A3D_FindRandomPoint-ru): Находит случайное место на земле вокруг точки, где что-то поместится, — например, точку спавна или упавший предмет.
- [A3D_CreateStaticObject](A3D_CreateStaticObject-ru): Создаёт физический объект, который никогда не движется, в форме коллизии модели.
