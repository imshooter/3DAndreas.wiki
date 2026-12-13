[English](A3D_SetAcceleration) | [Español](A3D_SetAcceleration-es) | [Português](A3D_SetAcceleration-pt-BR) | **Русский**

Толкает подвижный физический объект с постоянным ускорением, пока его не обнулят.

```pawn
native bool:A3D_SetAcceleration(Physic:physicid, Float:ax, Float:ay, Float:az);
```

## Параметры

| Параметр | Описание |
| --- | --- |
| `Physic:physicid` | Физический объект, который нужно толкать. |
| `Float:ax` | Ускорение по оси X, в метрах в секунду за секунду. |
| `Float:ay` | Ускорение по оси Y. |
| `Float:az` | Ускорение по оси Z. |

## Возвращает

- `true`, если ускорение задано.
- `false`, если `physicid` — не подвижный физический объект.

## Примечания

Ускорение применяется на каждом шаге поверх гравитации, пока его не установят в `0.0`, `0.0`, `0.0`. Оно действует как сила, равная массе, умноженной на ускорение, поэтому любой объект получает одно и то же ускорение независимо от массы. Ускоряемый объект никогда не приходит в покой.

Подходит для ветра, конвейерной ленты или ракеты.

## Пример

Ветер уносит воздушный шар на восток.

```pawn
stock Physic:LaunchBalloon(Float:x, Float:y, Float:z) {
    new const
        Physic:balloon = A3D_CreateSphere(-1, 0.4, x, y, z, 0.1)
    ;

    A3D_SetGravity(balloon, -0.5);
    A3D_SetAcceleration(balloon, 1.5, 0.0, 0.0);

    return balloon;
}
```

## См. также

- [A3D_ApplyImpulse](A3D_ApplyImpulse-ru): Толкает подвижный физический объект через его центр масс.
- [A3D_SetGravity](A3D_SetGravity-ru): Задаёт, насколько сильно падает подвижный физический объект.
- [A3D_SetVelocity](A3D_SetVelocity-ru): Задаёт скорость подвижного физического объекта и будит его.
