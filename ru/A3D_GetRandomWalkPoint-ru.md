[English](A3D_GetRandomWalkPoint) | [Español](A3D_GetRandomWalkPoint-es) | [Português](A3D_GetRandomWalkPoint-pt-BR) | **Русский**

Находит случайную точку навигационной сетки в пределах радиуса, до которой можно дойти от центра, — например, куда актёр пойдёт дальше.

```pawn
native bool:A3D_GetRandomWalkPoint(
    Float:x,
    Float:y,
    Float:z,
    Float:radius,
    &Float:walkX,
    &Float:walkY,
    &Float:walkZ
);
```

## Параметры

| Параметр | Описание |
| --- | --- |
| `Float:x` | Центр по оси X. |
| `Float:y` | Центр по оси Y. |
| `Float:z` | Центр по оси Z. |
| `Float:radius` | Расстояние от центра, в метрах. |
| `&Float:walkX` | Найденная точка по оси X. |
| `&Float:walkY` | Найденная точка по оси Y. |
| `&Float:walkZ` | Найденная точка по оси Z. |

## Возвращает

- `true`, если точка найдена.
- `false`, если центр вне сетки или навигационной сетки нет.

## Примечания

До точки можно дойти от центра, поэтому она никогда не оказывается за стеной, которую нельзя обойти, на крыше или в закрытом дворе. Точки распределяются по проходимой площади в пределах радиуса.

## Пример

Кладёт пикап в случайное место, до которого игрок может дойти.

```pawn
stock DropLoot(modelid, Float:x, Float:y, Float:z, Float:radius) {
    new
        Float:lootX,
        Float:lootY,
        Float:lootZ
    ;

    if (!A3D_GetRandomWalkPoint(x, y, z, radius, lootX, lootY, lootZ)) {
        return -1;
    }

    return CreatePickup(modelid, 1, lootX, lootY, lootZ + 0.5);
}
```

## См. также

- [A3D_GetNearestWalkPoint](A3D_GetNearestWalkPoint-ru): Находит ближайшую точку навигационной сетки, где может стоять пешеход.
- [A3D_FindRoute](A3D_FindRoute-ru): Находит лучший маршрут между двумя точками по путям игры.
