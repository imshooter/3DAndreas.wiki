[English](A3D_OverlapModel) | [Español](A3D_OverlapModel-es) | [Português](A3D_OverlapModel-pt-BR) | **Русский**

Находит всё, что пересекла бы модель в этой позиции, — например, перед тем как поставить объект.

Модель считается той формой, с которой она движется: формой из `models.json` или выпуклой оболочкой коллизии, которая закрывает пустоты полой модели.

```pawn
native A3D_OverlapModel(
    modelid,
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
| `modelid` | Модель, которую нужно поставить. |  |
| `Float:x` | Позиция по оси X. |  |
| `Float:y` | Позиция по оси Y. |  |
| `Float:z` | Позиция по оси Z. |  |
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
- `0`, если у модели нет ни коллизии, ни формы в `models.json`.

## Примечания

Модель считается выпуклой оболочкой, с которой она движется, и эта оболочка заполняет её пустоты. Стул считается блоком вокруг ножек, сиденья и спинки. Ответ точен для сплошных моделей и с запасом — для полых.

## Пример

Перечисляет, чего коснулась бы мебель.

```pawn
stock ListObstacles(playerid, modelid, Float:x, Float:y, Float:z, Float:angle) {
    new
        A3D_HIT:types[8],
        hitids[8]
    ;

    new const
        count = A3D_OverlapModel(
            modelid,

            x,
            y,
            z,

            0.0,
            0.0,
            angle,

            types,
            hitids,

            .flags = A3D_COLLIDE_ALL & ~A3D_COLLIDE_MAP
        )
    ;

    for (new i; i != count; ++i) {
        SendClientMessage(playerid, -1, "In the way: type %i, id %i.", _:types[i], hitids[i]);
    }
}
```

## См. также

- [A3D_IsModelColliding](A3D_IsModelColliding-ru): Коснулась бы чего-нибудь модель в этой позиции.
- [A3D_OverlapBox](A3D_OverlapBox-ru): Находит всё, что пересекает коробка, — например, место, нужное транспорту или объекту.
- [A3D_CreateStaticObject](A3D_CreateStaticObject-ru): Создаёт физический объект, который никогда не движется, в форме коллизии модели.
