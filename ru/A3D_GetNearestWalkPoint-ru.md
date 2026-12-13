[English](A3D_GetNearestWalkPoint) | [Español](A3D_GetNearestWalkPoint-es) | [Português](A3D_GetNearestWalkPoint-pt-BR) | **Русский**

Находит ближайшую точку навигационной сетки, где может стоять пешеход.

```pawn
native bool:A3D_GetNearestWalkPoint(
    Float:x,
    Float:y,
    Float:z,
    &Float:walkX,
    &Float:walkY,
    &Float:walkZ,
    Float:reach = 3.0
);
```

## Параметры

| Параметр | Описание | По умолчанию |
| --- | --- | --- |
| `Float:x` | Точка по оси X. |  |
| `Float:y` | Точка по оси Y. |  |
| `Float:z` | Точка по оси Z. |  |
| `&Float:walkX` | Точка сетки по оси X. |  |
| `&Float:walkY` | Точка сетки по оси Y. |  |
| `&Float:walkZ` | Точка сетки по оси Z. |  |
| `Float:reach` | Как далеко искать по горизонтали, в метрах. По вертикали ищется вдвое дальше. | `3.0` |

## Возвращает

- `true`, если сетка в пределах досягаемости.
- `false`, если нет или навигационной сетки нет вовсе.

## Примечания

Точка лежит на полу, где помещается человек ростом 1,8 метра, не ближе 35 сантиметров к любой стене, поэтому поставленный туда актёр или пикап стоит свободно. `reach` ищет на это расстояние по горизонтали и вдвое дальше вверх и вниз, поэтому точка внутри стены или в воздухе над полом находит пол.

## Пример

Ставит актёра на пол рядом с точкой.

```pawn
stock CreateActorOnFloor(skin, Float:x, Float:y, Float:z, Float:angle) {
    new
        Float:walkX,
        Float:walkY,
        Float:walkZ
    ;

    if (!A3D_GetNearestWalkPoint(x, y, z, walkX, walkY, walkZ)) {
        return INVALID_ACTOR_ID;
    }

    return CreateActor(skin, walkX, walkY, walkZ + 1.0, angle);
}
```

## См. также

- [A3D_GetRandomWalkPoint](A3D_GetRandomWalkPoint-ru): Находит случайную точку навигационной сетки в пределах радиуса, до которой можно дойти от центра, — например, куда актёр пойдёт дальше.
- [A3D_WalkRayCast](A3D_WalkRayCast-ru): Находит, где пешеход, идущий по прямой между двумя точками, упрётся в стену, здание, обрыв или воду.
- [A3D_GetNearestPathPoint](A3D_GetNearestPathPoint-ru): Находит ближайшую точку пути, которым может пользоваться маршрут, и направление пути в ней.
