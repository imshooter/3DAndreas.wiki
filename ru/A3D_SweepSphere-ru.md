[English](A3D_SweepSphere) | [Español](A3D_SweepSphere-es) | [Português](A3D_SweepSphere-pt-BR) | **Русский**

Протягивает сферу вдоль отрезка и находит, где она впервые чего-то коснётся.

Как `A3D_RayCast`, но для чего-то с размером: камеры, которая не должна заходить в стены, или места, где остановится брошенный предмет.

```pawn
native bool:A3D_SweepSphere(
    Float:radius,
    Float:startX,
    Float:startY,
    Float:startZ,
    Float:endX,
    Float:endY,
    Float:endZ,
    &Float:x,
    &Float:y,
    &Float:z,
    &A3D_HIT:type = A3D_HIT_MAP,
    &hitid = 0,
    &material = 0,
    worldid = -1,
    A3D_COLLIDE:flags = A3D_COLLIDE_ALL,
    interiorid = -1
);
```

## Параметры

| Параметр | Описание | По умолчанию |
| --- | --- | --- |
| `Float:radius` | Радиус сферы. |  |
| `Float:startX` | Начало её центра по оси X. |  |
| `Float:startY` | Начало по оси Y. |  |
| `Float:startZ` | Начало по оси Z. |  |
| `Float:endX` | Конец её центра по оси X. |  |
| `Float:endY` | Конец по оси Y. |  |
| `Float:endZ` | Конец по оси Z. |  |
| `&Float:x` | Центр, где она остановилась, по оси X, или конец, если она ничего не коснулась. |  |
| `&Float:y` | Центр по оси Y. |  |
| `&Float:z` | Центр по оси Z. |  |
| `&A3D_HIT:type` | Чего она коснулась. | `A3D_HIT_MAP` |
| `&hitid` | Модель объекта карты или физический объект, статический объект, игрок, транспорт или актёр, которого она коснулась. | `0` |
| `&material` | Поверхность игры, которой она коснулась; см. `A3D_GetMaterialName`. | `0` |
| `worldid` | Виртуальный мир для поиска или `-1` для всех миров. | `-1` |
| `A3D_COLLIDE:flags` | Чего может касаться сфера. | `A3D_COLLIDE_ALL` |
| `interiorid` | Интерьер, к которому относится поиск, или `-1` для всех интерьеров. | `-1` |

## Возвращает

- `true`, если сфера чего-то коснулась.
- `false`, если она дошла до конца или радиус не положительный.

## Примечания

У луча нет толщины, и он проскальзывает в щели, куда настоящий предмет бы не пролез. Протяжка двигает вдоль отрезка целую сферу и останавливает её при первом касании, а `x`, `y` и `z` — это её центр в этот момент. Если она ничего не коснулась, записывается конец отрезка, а натив возвращает `false`, так что точкой можно пользоваться всегда.

С `A3D_COLLIDE_WATER` протяжка также останавливается там, где её центр достигает поверхности воды. Всё остальное — как в [A3D_RayCast](A3D_RayCast-ru).

## Пример

Ставит камеру за игроком, не давая ей зайти в стену.

```pawn
stock SetCameraBehind(playerid, Float:distance) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:angle,
        Float:cameraX,
        Float:cameraY,
        Float:cameraZ
    ;

    GetPlayerPos(playerid, x, y, z);
    GetPlayerFacingAngle(playerid, angle);
    A3D_SweepSphere(
        0.3,

        x,
        y,
        z + 0.8,

        x + distance * floatsin(angle, degrees),
        y - distance * floatcos(angle, degrees),
        z + 1.5,

        cameraX,
        cameraY,
        cameraZ,

        .worldid = GetPlayerVirtualWorld(playerid),
        .flags = A3D_COLLIDE_MAP | A3D_COLLIDE_STATIC
    );
    SetPlayerCameraPos(playerid, cameraX, cameraY, cameraZ);
    SetPlayerCameraLookAt(playerid, x, y, z + 0.8);
}
```

## См. также

- [A3D_RayCast](A3D_RayCast-ru): Находит первое, во что попадает отрезок между двумя точками.
- [A3D_OverlapSphere](A3D_OverlapSphere-ru): Находит всё, что пересекает сфера.
- [A3D_PredictTrajectory](A3D_PredictTrajectory-ru): Отслеживает брошенный предмет, например гранату, и находит, где он впервые приземлится.
