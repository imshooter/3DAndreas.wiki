[English](A3D_GetMoveAngle) | [Español](A3D_GetMoveAngle-es) | [Português](A3D_GetMoveAngle-pt-BR) | **Русский**

Направление, в котором подвижный физический объект движется по земле, в виде угла поворота.

```pawn
native Float:A3D_GetMoveAngle(Physic:physicid);
```

## Параметры

| Параметр | Описание |
| --- | --- |
| `Physic:physicid` | Физический объект, который нужно прочитать. |

## Возвращает

- Угол в градусах: `0.0` — север, растёт к западу.
- `0.0`, если `physicid` — не подвижный физический объект.

## Примечания

Угол следует соглашению `GetPlayerFacingAngle`: `0.0` — север, `90.0` — запад, `180.0` — юг, `270.0` — восток. Вертикальная скорость не учитывается. Объект, который движется строго вверх или вниз или стоит на месте, даёт `0.0`.

## Пример

Поворачивает актёра-вратаря туда, откуда летит мяч.

```pawn
stock FaceBall(actorid, Physic:ball) {
    if (A3D_GetSpeed(ball) < 1.0) {
        return;
    }

    SetActorFacingAngle(actorid, A3D_GetMoveAngle(ball) + 180.0);
}
```

## См. также

- [A3D_GetVelocity](A3D_GetVelocity-ru): Скорость подвижного физического объекта.
- [A3D_GetSpeed](A3D_GetSpeed-ru): Скорость подвижного физического объекта.
