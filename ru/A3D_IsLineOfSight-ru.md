[English](A3D_IsLineOfSight) | [Español](A3D_IsLineOfSight-es) | [Português](A3D_IsLineOfSight-pt-BR) | **Русский**

Нет ли ничего между двумя точками.

Останавливается на первом найденном, поэтому дешевле `A3D_RayCast`.

```pawn
native bool:A3D_IsLineOfSight(
    Float:x1,
    Float:y1,
    Float:z1,
    Float:x2,
    Float:y2,
    Float:z2,
    worldid = -1,
    A3D_COLLIDE:flags = A3D_COLLIDE_MAP | A3D_COLLIDE_STATIC,
    interiorid = -1
);
```

## Параметры

| Параметр | Описание | По умолчанию |
| --- | --- | --- |
| `Float:x1` | Первая точка по оси X. |  |
| `Float:y1` | Первая точка по оси Y. |  |
| `Float:z1` | Первая точка по оси Z. |  |
| `Float:x2` | Вторая точка по оси X. |  |
| `Float:y2` | Вторая точка по оси Y. |  |
| `Float:z2` | Вторая точка по оси Z. |  |
| `worldid` | Виртуальный мир для поиска или `-1` для всех миров. | `-1` |
| `A3D_COLLIDE:flags` | Что закрывает обзор; по умолчанию карта и статические объекты. | `A3D_COLLIDE_MAP | A3D_COLLIDE_STATIC` |
| `interiorid` | Интерьер, к которому относится проверка, или `-1` для всех интерьеров. | `-1` |

## Возвращает

- `true`, если точки видят друг друга.
- `false`, если между ними что-то есть.

## Примечания

По умолчанию обзор закрывают только карта и статические объекты: игрок или машина на пути редко надолго кого-то скрывают. Другие флаги добавляют их. С `A3D_COLLIDE_WATER` закрывает и поверхность воды, поэтому ныряльщик не видит берега.

Запрос останавливается на первом найденном и не вычисляет точку, поэтому он дешевле [A3D_RayCast](A3D_RayCast-ru).

## Пример

Проверяет, видит ли актёр-охранник игрока, — от глаз до глаз.

```pawn
stock bool:DoesGuardSee(actorid, playerid) {
    new
        Float:guardX,
        Float:guardY,
        Float:guardZ,
        Float:x,
        Float:y,
        Float:z
    ;

    GetActorPos(actorid, guardX, guardY, guardZ);
    GetPlayerPos(playerid, x, y, z);

    return A3D_IsLineOfSight(
        guardX,
        guardY,
        guardZ + 0.7,

        x,
        y,
        z + 0.7,

        GetPlayerVirtualWorld(playerid)
    );
}
```

## См. также

- [A3D_RayCast](A3D_RayCast-ru): Находит первое, во что попадает отрезок между двумя точками.
- [A3D_GetPlayersInCone](A3D_GetPlayersInCone-ru): Находит игроков внутри конуса — например, в поле зрения охранника или в разлёте дроби, — начиная с ближайших.
- [A3D_IsPointOnScreen](A3D_IsPointOnScreen-ru): Видна ли точка на экране игрока.
