[English](A3D_OverlapSphere) | [Español](A3D_OverlapSphere-es) | [Português](A3D_OverlapSphere-pt-BR) | **Русский**

Находит всё, что пересекает сфера.

```pawn
native A3D_OverlapSphere(
    Float:x,
    Float:y,
    Float:z,
    Float:radius,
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
| `Float:x` | Центр по оси X. |  |
| `Float:y` | Центр по оси Y. |  |
| `Float:z` | Центр по оси Z. |  |
| `Float:radius` | Радиус сферы. |  |
| `A3D_HIT:types[]` | Что представляет собой каждая найденная вещь. |  |
| `hitids[]` | Какая это вещь, как `hitid` в `A3D_RayCast`. |  |
| `size` | Вместимость каждого массива. | `sizeof (hitids)` |
| `worldid` | Виртуальный мир для поиска или `-1` для всех миров. | `-1` |
| `A3D_COLLIDE:flags` | Что можно найти. | `A3D_COLLIDE_ALL` |
| `interiorid` | Интерьер, к которому относится поиск, или `-1` для всех интерьеров. | `-1` |

## Возвращает

- Число записанных вещей.

## Примечания

Каждое найденное тело записывается один раз, в произвольном порядке. Объект карты записывается как его модель, поэтому два объекта карты одной модели запишут эту модель оба. Игроки находятся только пешими, а зоны — никогда. См. [Типы попаданий](Hit-Types-ru).

Чтобы найти игроков, транспорт или актёров рядом с точкой, [A3D_GetPlayersInSphere](A3D_GetPlayersInSphere-ru) и родственные ей нативы измеряют от их позиции и сортируют по расстоянию.

## Пример

Считает физические объекты в радиусе двух метров от игрока.

```pawn
stock CountObjectsAround(playerid) {
    new
        Float:x,
        Float:y,
        Float:z,
        A3D_HIT:types[32],
        hitids[32]
    ;

    GetPlayerPos(playerid, x, y, z);

    return A3D_OverlapSphere(
        x,
        y,
        z,

        2.0,
        types,
        hitids,

        .worldid = GetPlayerVirtualWorld(playerid),
        .flags = A3D_COLLIDE_OBJECTS
    );
}
```

## См. также

- [A3D_OverlapBox](A3D_OverlapBox-ru): Находит всё, что пересекает коробка, — например, место, нужное транспорту или объекту.
- [A3D_OverlapModel](A3D_OverlapModel-ru): Находит всё, что пересекла бы модель в этой позиции, — например, перед тем как поставить объект.
- [A3D_GetPlayersInSphere](A3D_GetPlayersInSphere-ru): Находит игроков в пределах расстояния от точки, начиная с ближайших.
- [A3D_CreateExplosion](A3D_CreateExplosion-ru): Отталкивает подвижные физические объекты вокруг точки прочь от неё.
