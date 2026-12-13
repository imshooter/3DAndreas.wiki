[English](A3D_SetCollisionSpeed) | [Español](A3D_SetCollisionSpeed-es) | [Português](A3D_SetCollisionSpeed-pt-BR) | **Русский**

Задаёт самый слабый удар подвижного физического объекта, который вызывает `A3D_OnCollided`.

```pawn
native bool:A3D_SetCollisionSpeed(Physic:physicid, Float:speed);
```

## Параметры

| Параметр | Описание |
| --- | --- |
| `Physic:physicid` | Физический объект, который нужно изменить. |
| `Float:speed` | Скорость в метрах в секунду. Начальное значение — `3dandreas.collision_speed`. |

## Возвращает

- `true`, если скорость задана.
- `false`, если `physicid` — не подвижный физический объект или `speed` отрицательная.

## Примечания

Скорость удара — это скорость, с которой оба тела сближаются вдоль линии контакта. У мяча, катящегося по земле, скорость удара близка к нулю, а у мяча, падающего на неё, — это скорость падения. При `0.0` [A3D_OnCollided](A3D_OnCollided-ru) вызывается для каждого нового контакта, в котором тела движутся навстречу друг другу.

## Пример

Сообщает только о сильных ударах шара для сноса.

```pawn
stock Physic:CreateWreckingBall(Float:x, Float:y, Float:z) {
    new const
        Physic:ball = A3D_CreateSphere(-1, 1.0, x, y, z, 500.0)
    ;

    A3D_SetCollisionSpeed(ball, 4.0);

    return ball;
}
```

## См. также

- [A3D_OnCollided](A3D_OnCollided-ru): Подвижный физический объект ударился обо что-то быстрее своей скорости столкновения.
- [A3D_SetCollisions](A3D_SetCollisions-ru): Выбирает, с чем сталкивается подвижный физический объект.
