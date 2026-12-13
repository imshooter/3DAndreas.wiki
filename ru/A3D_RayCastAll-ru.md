[English](A3D_RayCastAll) | [Español](A3D_RayCastAll-es) | [Português](A3D_RayCastAll-pt-BR) | **Русский**

Находит всё, во что попадает отрезок, начиная с ближайшего.

В модель, сквозь которую проходит отрезок, есть попадание там, где он входит, и там, где выходит.

```pawn
native A3D_RayCastAll(
    Float:startX,
    Float:startY,
    Float:startZ,
    Float:endX,
    Float:endY,
    Float:endZ,
    Float:x[],
    Float:y[],
    Float:z[],
    A3D_HIT:types[],
    hitids[],
    materials[],
    size = sizeof (x),
    worldid = -1,
    A3D_COLLIDE:flags = A3D_COLLIDE_ALL,
    interiorid = -1
);
```

## Параметры

| Параметр | Описание | По умолчанию |
| --- | --- | --- |
| `Float:startX` | Начало отрезка по оси X. |  |
| `Float:startY` | Начало по оси Y. |  |
| `Float:startZ` | Начало по оси Z. |  |
| `Float:endX` | Конец отрезка по оси X. |  |
| `Float:endY` | Конец по оси Y. |  |
| `Float:endZ` | Конец по оси Z. |  |
| `Float:x[]` | Точки попаданий по оси X. |  |
| `Float:y[]` | Точки попаданий по оси Y. |  |
| `Float:z[]` | Точки попаданий по оси Z. |  |
| `A3D_HIT:types[]` | Во что попала каждая точка. |  |
| `hitids[]` | Во что именно попала каждая точка, как `hitid` в `A3D_RayCast`. |  |
| `materials[]` | Поверхность игры в каждой точке. |  |
| `size` | Вместимость каждого массива. | `sizeof (x)` |
| `worldid` | Виртуальный мир для поиска или `-1` для всех миров. | `-1` |
| `A3D_COLLIDE:flags` | Во что может попасть отрезок. | `A3D_COLLIDE_ALL` |
| `interiorid` | Интерьер, к которому относится поиск, или `-1` для всех интерьеров. | `-1` |

## Возвращает

- Число записанных точек.

## Примечания

Записываются все попадания вдоль отрезка, от ближнего к дальнему, пока массивы не заполнятся. Модель, сквозь которую проходит отрезок, даёт два попадания: где он входит и где выходит. С `A3D_COLLIDE_WATER` место, где отрезок пересекает воду, — одно из попаданий.

Возвращаемое значение считает записанные попадания, поэтому заполненный массив может означать, что часть попаданий не поместилась. В каждом из шести массивов должно быть по `size` ячеек.

## Пример

Считает стены карты между двумя точками, как их пробил бы выстрел.

```pawn
stock CountWalls(Float:x1, Float:y1, Float:z1, Float:x2, Float:y2, Float:z2) {
    new
        Float:x[16],
        Float:y[16],
        Float:z[16],
        A3D_HIT:types[16],
        hitids[16],
        materials[16]
    ;

    new const
        count = A3D_RayCastAll(
            x1,
            y1,
            z1,

            x2,
            y2,
            z2,

            x,
            y,
            z,

            types,
            hitids,
            materials,

            .flags = A3D_COLLIDE_MAP
        )
    ;

    return (count + 1) / 2;
}
```

## См. также

- [A3D_RayCast](A3D_RayCast-ru): Находит первое, во что попадает отрезок между двумя точками.
- [A3D_OverlapSphere](A3D_OverlapSphere-ru): Находит всё, что пересекает сфера.
