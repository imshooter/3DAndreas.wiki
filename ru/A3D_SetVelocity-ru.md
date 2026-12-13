[English](A3D_SetVelocity) | [Español](A3D_SetVelocity-es) | [Português](A3D_SetVelocity-pt-BR) | **Русский**

Задаёт скорость подвижного физического объекта и будит его.

```pawn
native bool:A3D_SetVelocity(Physic:physicid, Float:vx, Float:vy, Float:vz);
```

## Параметры

| Параметр | Описание |
| --- | --- |
| `Physic:physicid` | Физический объект, который нужно толкнуть. |
| `Float:vx` | Скорость по оси X, в метрах в секунду. |
| `Float:vy` | Скорость по оси Y, в метрах в секунду. |
| `Float:vz` | Скорость по оси Z, в метрах в секунду. |

## Возвращает

- `true`, если скорость задана.
- `false`, если `physicid` — не подвижный физический объект.

## Примечания

Скорость заменяет прежнюю, какой бы ни была масса объекта. Вращение сохраняется. Чтобы толкнуть на величину, зависящую от массы, используйте [A3D_ApplyImpulse](A3D_ApplyImpulse-ru).

## Пример

Отпинывает мяч от игрока — вдоль земли и чуть вверх.

```pawn
stock KickBall(playerid, Physic:ball, Float:speed) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:ballX,
        Float:ballY,
        Float:ballZ,
        Float:distance
    ;

    GetPlayerPos(playerid, x, y, z);

    if (!A3D_GetPosition(ball, ballX, ballY, ballZ)) {
        return;
    }

    distance = VectorSize(ballX - x, ballY - y, 0.0);

    if (distance == 0.0) {
        return;
    }

    A3D_SetVelocity(
        ball,
        (ballX - x) / distance * speed,
        (ballY - y) / distance * speed,
        speed * 0.3
    );
}
```

## См. также

- [A3D_GetVelocity](A3D_GetVelocity-ru): Скорость подвижного физического объекта.
- [A3D_ApplyImpulse](A3D_ApplyImpulse-ru): Толкает подвижный физический объект через его центр масс.
- [A3D_SetAcceleration](A3D_SetAcceleration-ru): Толкает подвижный физический объект с постоянным ускорением, пока его не обнулят.
- [A3D_GetSpeed](A3D_GetSpeed-ru): Скорость подвижного физического объекта.
