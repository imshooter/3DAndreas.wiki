[English](A3D_RayCast) | [Español](A3D_RayCast-es) | [Português](A3D_RayCast-pt-BR) | **Русский**

Находит первое, во что попадает отрезок между двумя точками.

В поверхности карты можно попасть с обеих сторон, потому что коллизия игры односторонняя. В зоны попасть нельзя, в игроков — только в пеших, а отрезок, начинающийся внутри коробки, сферы, игрока или транспорта, выходит из них, не замечая их.

```pawn
native bool:A3D_RayCast(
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
| `Float:startX` | Начало отрезка по оси X. |  |
| `Float:startY` | Начало по оси Y. |  |
| `Float:startZ` | Начало по оси Z. |  |
| `Float:endX` | Конец отрезка по оси X. |  |
| `Float:endY` | Конец по оси Y. |  |
| `Float:endZ` | Конец по оси Z. |  |
| `&Float:x` | Точка попадания по оси X. |  |
| `&Float:y` | Точка попадания по оси Y. |  |
| `&Float:z` | Точка попадания по оси Z. |  |
| `&A3D_HIT:type` | Во что попали. | `A3D_HIT_MAP` |
| `&hitid` | Модель объекта карты или физический объект, статический объект, игрок, транспорт или актёр, в которого попали. | `0` |
| `&material` | Поверхность игры, в которую попали; см. `A3D_GetMaterialName`. | `0` |
| `worldid` | Виртуальный мир для поиска или `-1` для всех миров. | `-1` |
| `A3D_COLLIDE:flags` | Во что может попасть отрезок. | `A3D_COLLIDE_ALL` |
| `interiorid` | Интерьер, к которому относится поиск, или `-1` для всех интерьеров. | `-1` |

## Возвращает

- `true`, если во что-то попали.
- `false`, если отрезок свободен.

## Примечания

Отрезок проходится от начала до конца, и сохраняется ближайшее попадание. Общее для всех запросов описано на странице [Запросы к миру](World-Queries-ru). Вкратце:

- В грани карты можно попасть с обеих сторон, поэтому луч изнутри здания упирается в его стены. В сферы, коробки, игроков, транспорт и актёров можно попасть только снаружи, поэтому луч, начинающийся внутри игрока, выходит из него, не замечая его.
- `hitid` — это модель объекта карты, id физического или статического объекта или id игрока, транспорта или актёра, в которого попали. См. [Типы попаданий](Hit-Types-ru).
- `material` — поверхность игры, в которую попали, от `0` до `178`. См. [Поверхности](Surfaces-ru).
- Вода останавливает луч, только если в `flags` есть `A3D_COLLIDE_WATER`. Попадание в воду даёт `A3D_HIT_WATER` с `0` в качестве id и поверхности.
- В зоны попасть нельзя, а в игроков — только пока они пешком. Игрок в транспорте находится внутри его коробки.

Луч на 100 метров стоит около 1,6 микросекунды. См. [Производительность](Performance-ru).

## Пример

Сообщает игроку, что перед ним.

```pawn
public OnPlayerCommandText(playerid, cmdtext[]) {
    if (strcmp(cmdtext, "/ahead", true) == 0) {
        new
            Float:x,
            Float:y,
            Float:z,
            Float:angle,
            Float:hitX,
            Float:hitY,
            Float:hitZ,
            A3D_HIT:type,
            hitid,
            material
        ;

        GetPlayerPos(playerid, x, y, z);
        GetPlayerFacingAngle(playerid, angle);

        if (!A3D_RayCast(
            x,
            y,
            z + 0.5,

            x - 50.0 * floatsin(angle, degrees),
            y + 50.0 * floatcos(angle, degrees),
            z + 0.5,

            hitX,
            hitY,
            hitZ,

            type,
            hitid,
            material,
            GetPlayerVirtualWorld(playerid)
        )) {
            SendClientMessage(playerid, -1, "Nothing within 50 metres ahead.");

            return 1;
        }

        SendClientMessage(
            playerid,
            -1,
            "Something of type %i with id %i stands %.1f metres ahead.",
            _:type,
            hitid,
            GetPlayerDistanceFromPoint(playerid, hitX, hitY, hitZ)
        );

        return 1;
    }

    return 0;
}
```

## См. также

- [A3D_RayCastNormal](A3D_RayCastNormal-ru): Находит первое, во что попадает отрезок, и направление, в котором смотрит его поверхность в этой точке.
- [A3D_RayCastAll](A3D_RayCastAll-ru): Находит всё, во что попадает отрезок, начиная с ближайшего.
- [A3D_IsLineOfSight](A3D_IsLineOfSight-ru): Нет ли ничего между двумя точками.
- [A3D_FindGround](A3D_FindGround-ru): Находит землю под точкой.
- [A3D_SweepSphere](A3D_SweepSphere-ru): Протягивает сферу вдоль отрезка и находит, где она впервые чего-то коснётся.
