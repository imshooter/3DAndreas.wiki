[English](A3D_CreateSphere) | [Español](A3D_CreateSphere-es) | [Português](A3D_CreateSphere-pt-BR) | **Русский**

Создаёт подвижный физический объект в форме сферы.

```pawn
native Physic:A3D_CreateSphere(
    modelid,
    Float:radius,
    Float:x,
    Float:y,
    Float:z,
    Float:mass = 1.0,
    worldid = -1,
    interiorid = -1
);
```

## Параметры

| Параметр | Описание | По умолчанию |
| --- | --- | --- |
| `modelid` | Отображаемая модель или `-1`, если без модели. |  |
| `Float:radius` | Радиус сферы. |  |
| `Float:x` | Позиция по оси X. |  |
| `Float:y` | Позиция по оси Y. |  |
| `Float:z` | Позиция по оси Z. |  |
| `Float:mass` | Масса в килограммах. | `1.0` |
| `worldid` | Виртуальный мир, в котором она сталкивается, или `-1` для всех миров. | `-1` |
| `interiorid` | Интерьер, к которому она относится, или `-1` для всех интерьеров. | `-1` |

## Возвращает

- Физический объект.
- `INVALID_PHYSIC_ID`, если радиус не положительный или мир заполнен.

## Примечания

Сфера — самое дешёвое тело и единственное, которое катится без раскачивания. Она подходит для мячей, камней и всего круглого. Модель решает только то, что видят игроки, поэтому её размер должен совпадать с радиусом. Радиус модели даёт [A3D_GetModelBoundingSphere](A3D_GetModelBoundingSphere-ru).

С моделью `-1` ничего не показывается. Такая сфера всё равно движется, сталкивается и вызывает колбэки, так что из неё получается зонд или тело для объекта стримера, переданного через [A3D_AttachDynamicObject](A3D_AttachDynamicObject-ru).

Поверхность сферы — `0`, то есть `DEFAULT`. Всё остальное — как в [A3D_CreateObject](A3D_CreateObject-ru).

## Пример

Бросает пляжный мяч туда, куда смотрит камера игрока.

```pawn
stock Physic:ThrowBeachBall(playerid) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:frontX,
        Float:frontY,
        Float:frontZ,
        Physic:ball
    ;

    GetPlayerPos(playerid, x, y, z);
    GetPlayerCameraFrontVector(playerid, frontX, frontY, frontZ);
    ball = A3D_CreateSphere(
        1598,
        0.3,

        x + frontX,
        y + frontY,
        z + 0.6,

        0.5,
        GetPlayerVirtualWorld(playerid)
    );

    if (ball == INVALID_PHYSIC_ID) {
        return INVALID_PHYSIC_ID;
    }

    A3D_SetBounce(ball, 0.8);
    A3D_SetVelocity(ball, frontX * 12.0, frontY * 12.0, frontZ * 12.0 + 2.0);

    return ball;
}
```

## См. также

- [A3D_CreateObject](A3D_CreateObject-ru): Создаёт подвижный физический объект в форме коллизии модели или такой, как модель описана в `models.json`.
- [A3D_CreateBox](A3D_CreateBox-ru): Создаёт подвижный физический объект в форме коробки.
- [A3D_GetModelBoundingSphere](A3D_GetModelBoundingSphere-ru): Находит сферу, в которую помещается модель, вокруг её позиции.
- [A3D_SetVelocity](A3D_SetVelocity-ru): Задаёт скорость подвижного физического объекта и будит его.
- [A3D_SetRollingFriction](A3D_SetRollingFriction-ru): Замедляет подвижный физический объект на постоянную величину, как шар, катящийся по сукну.
