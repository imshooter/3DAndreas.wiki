[English](A3D_GetReflection) | [Español](A3D_GetReflection-es) | [Português](A3D_GetReflection-pt-BR) | **Русский**

Находит направление, в котором что-то полетит после отскока от поверхности, — например, срикошетившая пуля.

```pawn
native bool:A3D_GetReflection(
    Float:directionX,
    Float:directionY,
    Float:directionZ,
    Float:normalX,
    Float:normalY,
    Float:normalZ,
    &Float:x,
    &Float:y,
    &Float:z
);
```

## Параметры

| Параметр | Описание |
| --- | --- |
| `Float:directionX` | Направление до отскока по оси X. |
| `Float:directionY` | Направление по оси Y. |
| `Float:directionZ` | Направление по оси Z. |
| `Float:normalX` | Нормаль поверхности по оси X. |
| `Float:normalY` | Нормаль по оси Y. |
| `Float:normalZ` | Нормаль по оси Z. |
| `&Float:x` | Направление после отскока по оси X, той же длины, что и до. |
| `&Float:y` | Направление по оси Y. |
| `&Float:z` | Направление по оси Z. |

## Возвращает

- `true`, если направление записано.
- `false`, если у нормали нет длины.

## Примечания

Направление зеркально отражается от поверхности: часть вдоль нормали меняет знак, а часть вдоль поверхности сохраняется. Длина тоже сохраняется, поэтому скорость отражается в скорость после идеального отскока.

## Пример

Отслеживает пулю, которая один раз рикошетит от карты.

```pawn
stock bool:GetRicochetEnd(
    Float:x,
    Float:y,
    Float:z,
    Float:directionX,
    Float:directionY,
    Float:directionZ,
    &Float:endX,
    &Float:endY,
    &Float:endZ
) {
    new
        Float:hitX,
        Float:hitY,
        Float:hitZ,
        Float:normalX,
        Float:normalY,
        Float:normalZ,
        Float:bounceX,
        Float:bounceY,
        Float:bounceZ
    ;

    if (!A3D_RayCastNormal(
        x,
        y,
        z,

        x + directionX * 100.0,
        y + directionY * 100.0,
        z + directionZ * 100.0,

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

    A3D_GetReflection(
        directionX,
        directionY,
        directionZ,

        normalX,
        normalY,
        normalZ,

        bounceX,
        bounceY,
        bounceZ
    );

    return A3D_RayCast(
        hitX,
        hitY,
        hitZ,

        hitX + bounceX * 50.0,
        hitY + bounceY * 50.0,
        hitZ + bounceZ * 50.0,

        endX,
        endY,
        endZ
    );
}
```

## См. также

- [A3D_RayCastNormal](A3D_RayCastNormal-ru): Находит первое, во что попадает отрезок, и направление, в котором смотрит его поверхность в этой точке.
- [A3D_GetSurfaceRotation](A3D_GetSurfaceRotation-ru): Находит поворот, который ставит объект на поверхность, — например, ящик на склон.
