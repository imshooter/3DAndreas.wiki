[English](A3D_GetMaterialName) | [Español](A3D_GetMaterialName-es) | [Português](A3D_GetMaterialName-pt-BR) | **Русский**

Находит имя, которое игра даёт поверхности, например `TARMAC` или `GRASS_SHORT_LUSH`.

```pawn
native bool:A3D_GetMaterialName(material, name[], size = sizeof (name));
```

## Параметры

| Параметр | Описание | По умолчанию |
| --- | --- | --- |
| `material` | Поверхность, как её возвращают нативы, которые во что-то попадают. |  |
| `name[]` | Имя. |  |
| `size` | Вместимость `name`. | `sizeof (name)` |

## Возвращает

- `true`, если имя записано.
- `false`, если такой поверхности нет или в базе нет поверхностей.

## Примечания

Имена взяты из `surfinfo.dat`: `TARMAC`, `GRASS_SHORT_LUSH`, `WOOD_SOLID` и так далее. Все 179 перечислены на странице [Поверхности](Surfaces-ru). У игроков поверхность `PED`, у транспорта — `CAR`.

В базе ColAndreas поверхностей нет, и натив возвращает `false`.

## Пример

Сообщает игроку, на чём он стоит.

```pawn
stock TellGround(playerid) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:hitX,
        Float:hitY,
        Float:hitZ,
        A3D_HIT:type,
        hitid,
        material,
        name[32]
    ;

    GetPlayerPos(playerid, x, y, z);

    if (!A3D_RayCast(
        x,
        y,
        z,

        x,
        y,
        z - 3.0,

        hitX,
        hitY,
        hitZ,

        type,
        hitid,
        material,

        .flags = A3D_COLLIDE_MAP
    )) {
        return;
    }

    if (!A3D_GetMaterialName(material, name)) {
        return;
    }

    SendClientMessage(playerid, -1, "You stand on %s.", name);
}
```

## См. также

- [A3D_GetMaterialFlags](A3D_GetMaterialFlags-ru): Находит, что игра говорит о поверхности: например, пролетают ли сквозь неё пули и не песок ли это, стекло или лестница.
- [A3D_RayCast](A3D_RayCast-ru): Находит первое, во что попадает отрезок между двумя точками.
