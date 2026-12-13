[English](A3D_RayCastNormal) | [Español](A3D_RayCastNormal-es) | [Português](A3D_RayCastNormal-pt-BR) | **Русский**

Находит первое, во что попадает отрезок, и направление, в котором смотрит его поверхность в этой точке.

Нормаль направлена к началу отрезка. Ровный пол даёт `0.0`, `0.0`, `1.0`.

```pawn
native bool:A3D_RayCastNormal(
    Float:startX,
    Float:startY,
    Float:startZ,
    Float:endX,
    Float:endY,
    Float:endZ,
    &Float:x,
    &Float:y,
    &Float:z,
    &Float:normalX,
    &Float:normalY,
    &Float:normalZ,
    &A3D_HIT:type = A3D_HIT_MAP,
    &hitid = 0,
    &material = 0,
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
| `&Float:x` | Точка попадания по оси X. |  |
| `&Float:y` | Точка попадания по оси Y. |  |
| `&Float:z` | Точка попадания по оси Z. |  |
| `&Float:normalX` | Нормаль поверхности по оси X. |  |
| `&Float:normalY` | Нормаль по оси Y. |  |
| `&Float:normalZ` | Нормаль по оси Z. |  |
| `&A3D_HIT:type` | Во что попали. | `A3D_HIT_MAP` |
| `&hitid` | Модель объекта карты или физический объект, статический объект, игрок, транспорт или актёр, в которого попали. | `0` |
| `&material` | Поверхность игры, в которую попали; см. `A3D_GetMaterialName`. | `0` |
| `worldid` | Виртуальный мир для поиска или `-1` для всех миров. | `-1` |
| `A3D_COLLIDE:flags` | Во что может попасть отрезок. | `A3D_COLLIDE_ALL` |
| `interiorid` | Интерьер, к которому относится поиск, или `-1` для всех интерьеров. | `-1` |

## Возвращает

- `true`, если во что-то попали.
- `false`, если отрезок свободен.

## Примечания

Нормаль имеет длину один метр и смотрит к началу отрезка, с какой бы стороны грани ни было попадание. Пол даёт `0.0`, `0.0`, `1.0`, а стена — нормаль без составляющей Z. Вода даёт `0.0`, `0.0`, `1.0` или `-1.0` для луча, который идёт в неё снизу вверх.

Всё остальное — как в [A3D_RayCast](A3D_RayCast-ru).

## Пример

Проверяет, не слишком ли крута земля под игроком, чтобы на ней стоять.

```pawn
stock bool:IsOnSteepGround(playerid) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:hitX,
        Float:hitY,
        Float:hitZ,
        Float:normalX,
        Float:normalY,
        Float:normalZ
    ;

    GetPlayerPos(playerid, x, y, z);

    if (!A3D_RayCastNormal(
        x,
        y,
        z,

        x,
        y,
        z - 3.0,

        hitX,
        hitY,
        hitZ,

        normalX,
        normalY,
        normalZ,

        .flags = A3D_COLLIDE_MAP
    )) {
        return false;
    }

    return normalZ < 0.7;
}
```

## См. также

- [A3D_RayCast](A3D_RayCast-ru): Находит первое, во что попадает отрезок между двумя точками.
- [A3D_GetSurfaceRotation](A3D_GetSurfaceRotation-ru): Находит поворот, который ставит объект на поверхность, — например, ящик на склон.
- [A3D_GetReflection](A3D_GetReflection-ru): Находит направление, в котором что-то полетит после отскока от поверхности, — например, срикошетившая пуля.
