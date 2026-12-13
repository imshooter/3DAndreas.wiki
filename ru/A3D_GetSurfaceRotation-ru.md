[English](A3D_GetSurfaceRotation) | [Español](A3D_GetSurfaceRotation-es) | [Português](A3D_GetSurfaceRotation-pt-BR) | **Русский**

Находит поворот, который ставит объект на поверхность, — например, ящик на склон.

Сначала объект поворачивается на `heading` вокруг своей вертикальной оси, как угол поворота, а затем его вертикальная ось следует за нормалью. Нормаль поверхности даёт `A3D_RayCastNormal`.

```pawn
native bool:A3D_GetSurfaceRotation(
    Float:normalX,
    Float:normalY,
    Float:normalZ,
    &Float:rx,
    &Float:ry,
    &Float:rz,
    Float:heading = 0.0
);
```

## Параметры

| Параметр | Описание | По умолчанию |
| --- | --- | --- |
| `Float:normalX` | Нормаль поверхности по оси X. |  |
| `Float:normalY` | Нормаль по оси Y. |  |
| `Float:normalZ` | Нормаль по оси Z. |  |
| `&Float:rx` | Поворот по оси X. |  |
| `&Float:ry` | Поворот по оси Y. |  |
| `&Float:rz` | Поворот по оси Z. |  |
| `Float:heading` | Угол поворота объекта в градусах. | `0.0` |

## Возвращает

- `true`, если поворот записан.
- `false`, если у нормали нет длины.

## Примечания

Сначала объект поворачивается на `heading` вокруг вертикальной оси, как угол поворота, а затем его вертикальная ось кратчайшим путём наклоняется к нормали. На ровной земле результат — `0.0`, `0.0` и угол поворота. На склоне объект наклоняется вместе с землёй и по возможности смотрит в направлении угла поворота.

## Пример

Ставит ящик на землю под точкой с наклоном по склону.

```pawn
stock PlaceCrate(Float:x, Float:y, Float:z, Float:heading) {
    new
        Float:hitX,
        Float:hitY,
        Float:hitZ,
        Float:normalX,
        Float:normalY,
        Float:normalZ,
        Float:rx,
        Float:ry,
        Float:rz
    ;

    if (!A3D_RayCastNormal(
        x,
        y,
        z,

        x,
        y,
        z - 50.0,

        hitX,
        hitY,
        hitZ,

        normalX,
        normalY,
        normalZ,

        .flags = A3D_COLLIDE_MAP
    )) {
        return INVALID_OBJECT_ID;
    }

    A3D_GetSurfaceRotation(normalX, normalY, normalZ, rx, ry, rz, heading);

    return CreateObject(
        1271,

        hitX + normalX * 0.35,
        hitY + normalY * 0.35,
        hitZ + normalZ * 0.35,

        rx,
        ry,
        rz
    );
}
```

## См. также

- [A3D_RayCastNormal](A3D_RayCastNormal-ru): Находит первое, во что попадает отрезок, и направление, в котором смотрит его поверхность в этой точке.
- [A3D_GetLookRotation](A3D_GetLookRotation-ru): Находит поворот, который разворачивает перед объекта, его ось Y, к точке, — например, для камеры или турели.
- [A3D_SetRotation](A3D_SetRotation-ru): Сразу поворачивает физический объект в новое положение.
