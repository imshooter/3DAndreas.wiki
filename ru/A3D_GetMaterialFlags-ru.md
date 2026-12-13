[English](A3D_GetMaterialFlags) | [Español](A3D_GetMaterialFlags-es) | [Português](A3D_GetMaterialFlags-pt-BR) | **Русский**

Находит, что игра говорит о поверхности: например, пролетают ли сквозь неё пули и не песок ли это, стекло или лестница.

```pawn
native A3D_MATERIAL:A3D_GetMaterialFlags(material);
```

## Параметры

| Параметр | Описание |
| --- | --- |
| `material` | Поверхность, которую нужно прочитать. |

## Возвращает

- Флаги поверхности.
- `A3D_MATERIAL:0`, если такой поверхности нет или в базе нет поверхностей.

## Примечания

Каждый флаг — это столбец `surfinfo.dat`, ненулевой для этой поверхности. Флаги всех поверхностей перечислены на странице [Поверхности](Surfaces-ru). Чаще всего скрипты используют эти:

| Флаг | Значение |
| --- | --- |
| `A3D_MATERIAL_SHOOT_THROUGH` | Пули пролетают насквозь, как сквозь сетчатый забор. |
| `A3D_MATERIAL_SEE_THROUGH` | Сквозь неё видно, как сквозь забор или стекло. |
| `A3D_MATERIAL_GLASS` | Поверхность — стекло. |
| `A3D_MATERIAL_STAIRS` | Поверхность — ступень лестницы. |
| `A3D_MATERIAL_SAND` | Поверхность — песок. |
| `A3D_MATERIAL_WATER` | Поверхность — вода, например фонтан. |
| `A3D_MATERIAL_NO_SPRINT` | Игроки не могут бежать по ней со всех ног. |
| `A3D_MATERIAL_CLIMBABLE` | Игроки могут на неё забраться. |

## Пример

Выстрел, который проходит сквозь сетчатые заборы и останавливается на первой стене.

```pawn
stock bool:GetShotEnd(
    Float:x1,
    Float:y1,
    Float:z1,
    Float:x2,
    Float:y2,
    Float:z2,
    &Float:endX,
    &Float:endY,
    &Float:endZ
) {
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
            materials
        )
    ;

    for (new i; i != count; ++i) {
        if ((A3D_GetMaterialFlags(materials[i]) & A3D_MATERIAL_SHOOT_THROUGH) != A3D_MATERIAL:0) {
            continue;
        }

        endX = x[i];
        endY = y[i];
        endZ = z[i];

        return true;
    }

    return false;
}
```

## См. также

- [A3D_GetMaterialName](A3D_GetMaterialName-ru): Находит имя, которое игра даёт поверхности, например `TARMAC` или `GRASS_SHORT_LUSH`.
- [A3D_RayCastAll](A3D_RayCastAll-ru): Находит всё, во что попадает отрезок, начиная с ближайшего.
