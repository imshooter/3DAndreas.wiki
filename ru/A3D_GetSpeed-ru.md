[English](A3D_GetSpeed) | [Español](A3D_GetSpeed-es) | [Português](A3D_GetSpeed-pt-BR) | **Русский**

Скорость подвижного физического объекта.

```pawn
native Float:A3D_GetSpeed(Physic:physicid);
```

## Параметры

| Параметр | Описание |
| --- | --- |
| `Physic:physicid` | Физический объект, который нужно прочитать. |

## Возвращает

- Скорость в метрах в секунду.
- `0.0`, если `physicid` — не подвижный физический объект.

## Примечания

Длина вектора скорости по всем осям. Скорость удара передаётся в [A3D_OnCollided](A3D_OnCollided-ru).

## Пример

```pawn
stock bool:IsShotHard(Physic:ball) {
    return A3D_GetSpeed(ball) > 15.0;
}
```

## См. также

- [A3D_GetVelocity](A3D_GetVelocity-ru): Скорость подвижного физического объекта.
- [A3D_GetMoveAngle](A3D_GetMoveAngle-ru): Направление, в котором подвижный физический объект движется по земле, в виде угла поворота.
- [A3D_OnCollided](A3D_OnCollided-ru): Подвижный физический объект ударился обо что-то быстрее своей скорости столкновения.
