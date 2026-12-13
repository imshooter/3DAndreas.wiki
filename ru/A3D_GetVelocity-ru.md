[English](A3D_GetVelocity) | [Español](A3D_GetVelocity-es) | [Português](A3D_GetVelocity-pt-BR) | **Русский**

Скорость подвижного физического объекта.

```pawn
native bool:A3D_GetVelocity(Physic:physicid, &Float:vx, &Float:vy, &Float:vz);
```

## Параметры

| Параметр | Описание |
| --- | --- |
| `Physic:physicid` | Физический объект, который нужно прочитать. |
| `&Float:vx` | Скорость по оси X, в метрах в секунду. |
| `&Float:vy` | Скорость по оси Y, в метрах в секунду. |
| `&Float:vz` | Скорость по оси Z, в метрах в секунду. |

## Возвращает

- `true`, если скорость записана.
- `false`, если `physicid` — не подвижный физический объект.

## Примечания

Это скорость центра масс. Объект в покое даёт нули.

## Пример

```pawn
stock bool:IsFalling(Physic:physicid) {
    new
        Float:vx,
        Float:vy,
        Float:vz
    ;

    if (!A3D_GetVelocity(physicid, vx, vy, vz)) {
        return false;
    }

    return vz < -1.0;
}
```

## См. также

- [A3D_SetVelocity](A3D_SetVelocity-ru): Задаёт скорость подвижного физического объекта и будит его.
- [A3D_GetSpeed](A3D_GetSpeed-ru): Скорость подвижного физического объекта.
- [A3D_GetMoveAngle](A3D_GetMoveAngle-ru): Направление, в котором подвижный физический объект движется по земле, в виде угла поворота.
