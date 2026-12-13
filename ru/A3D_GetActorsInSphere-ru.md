[English](A3D_GetActorsInSphere) | [Español](A3D_GetActorsInSphere-es) | [Português](A3D_GetActorsInSphere-pt-BR) | **Русский**

Находит актёров в пределах расстояния от точки, начиная с ближайших.

```pawn
native A3D_GetActorsInSphere(
    Float:x,
    Float:y,
    Float:z,
    Float:radius,
    actors[],
    size = sizeof (actors),
    worldid = -1,
    bool:sight = false
);
```

## Параметры

| Параметр | Описание | По умолчанию |
| --- | --- | --- |
| `Float:x` | Центр по оси X. |  |
| `Float:y` | Центр по оси Y. |  |
| `Float:z` | Центр по оси Z. |  |
| `Float:radius` | Расстояние от центра. |  |
| `actors[]` | Найденные актёры. |  |
| `size` | Вместимость `actors`. | `sizeof (actors)` |
| `worldid` | Виртуальный мир актёров или `-1` для любого. | `-1` |
| `bool:sight` | Должен ли центр их видеть с учётом карты и статических объектов на пути. | `false` |

## Возвращает

- Число записанных актёров.

## Примечания

У актёров нет интерьера, поэтому их фильтрует только виртуальный мир. С `sight` линия от центра до груди каждого актёра должна быть свободна от карты и статических объектов. Актёры записываются от ближнего к дальнему.

## Пример

Актёры рядом с выстрелом поднимают руки.

```pawn
public OnPlayerWeaponShot(playerid, WEAPON:weaponid, BULLET_HIT_TYPE:hittype, hitid, Float:fX, Float:fY, Float:fZ) {
    new
        Float:x,
        Float:y,
        Float:z,
        actors[16],
        count
    ;

    GetPlayerPos(playerid, x, y, z);
    count = A3D_GetActorsInSphere(
        x,
        y,
        z,

        15.0,
        actors,

        .worldid = GetPlayerVirtualWorld(playerid)
    );

    for (new i; i != count; ++i) {
        ApplyActorAnimation(actors[i], "SHOP", "SHP_Rob_HandsUp", 4.1, false, true, true, true, 0);
    }

    return 1;
}
```

## См. также

- [A3D_GetActorsInCone](A3D_GetActorsInCone-ru): Находит актёров внутри конуса — например, в поле зрения охранника, — начиная с ближайших.
- [A3D_GetPlayersInSphere](A3D_GetPlayersInSphere-ru): Находит игроков в пределах расстояния от точки, начиная с ближайших.
