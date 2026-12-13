[English](A3D_WalkRayCast) | [Español](A3D_WalkRayCast-es) | [Português](A3D_WalkRayCast-pt-BR) | **Русский**

Находит, где пешеход, идущий по прямой между двумя точками, упрётся в стену, здание, обрыв или воду.

Путь идёт по земле, вверх и вниз по склонам и лестницам. Если начало вне сетки, путь останавливается в начале.

```pawn
native bool:A3D_WalkRayCast(
    Float:fromX,
    Float:fromY,
    Float:fromZ,
    Float:toX,
    Float:toY,
    Float:toZ,
    &Float:x = 0.0,
    &Float:y = 0.0,
    &Float:z = 0.0
);
```

## Параметры

| Параметр | Описание | По умолчанию |
| --- | --- | --- |
| `Float:fromX` | Начало по оси X. |  |
| `Float:fromY` | Начало по оси Y. |  |
| `Float:fromZ` | Начало по оси Z. |  |
| `Float:toX` | Конец по оси X. |  |
| `Float:toY` | Конец по оси Y. |  |
| `Float:toZ` | Конец по оси Z. |  |
| `&Float:x` | Где путь останавливается, по оси X. | `0.0` |
| `&Float:y` | Где путь останавливается, по оси Y. | `0.0` |
| `&Float:z` | Где путь останавливается, по оси Z. | `0.0` |

## Возвращает

- `true`, если путь прерван.
- `false`, если путь свободен.

## Примечания

В отличие от [A3D_IsLineOfSight](A3D_IsLineOfSight-ru), путь идёт по полу. Его останавливают стена, забор, ступень выше 45 сантиметров, обрыв или глубокая вода, а щель под забором или окно его не пропускают. Важно только, где конец лежит на полу, а не его высота.

## Пример

Может ли игрок добежать до другого по прямой.

```pawn
stock bool:CanRunStraightTo(playerid, targetid) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:targetX,
        Float:targetY,
        Float:targetZ
    ;

    GetPlayerPos(playerid, x, y, z);
    GetPlayerPos(targetid, targetX, targetY, targetZ);

    return !A3D_WalkRayCast(x, y, z, targetX, targetY, targetZ);
}
```

## См. также

- [A3D_IsLineOfSight](A3D_IsLineOfSight-ru): Нет ли ничего между двумя точками.
- [A3D_GetNearestWalkPoint](A3D_GetNearestWalkPoint-ru): Находит ближайшую точку навигационной сетки, где может стоять пешеход.
