[English](A3D_GetPlayersInSphere) | [Español](A3D_GetPlayersInSphere-es) | [Português](A3D_GetPlayersInSphere-pt-BR) | **Русский**

Находит игроков в пределах расстояния от точки, начиная с ближайших.

Игроки, которые не заспавнились, мертвы или наблюдают, исключаются.

```pawn
native A3D_GetPlayersInSphere(
    Float:x,
    Float:y,
    Float:z,
    Float:radius,
    players[],
    size = sizeof (players),
    worldid = -1,
    interiorid = -1,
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
| `players[]` | Найденные игроки. |  |
| `size` | Вместимость `players`. | `sizeof (players)` |
| `worldid` | Виртуальный мир игроков или `-1` для любого. | `-1` |
| `interiorid` | Интерьер игроков или `-1` для любого. | `-1` |
| `bool:sight` | Должен ли центр их видеть с учётом карты и статических объектов на пути. | `false` |

## Возвращает

- Число записанных игроков.

## Примечания

Игрок измеряется от своей позиции — центра тела примерно в метре над ступнями. Игроки, которые не заспавнились, мертвы или наблюдают, исключаются. Игроки в транспорте тоже находятся, по своей собственной позиции.

С `sight` линия от центра до груди каждого игрока должна быть свободна от карты и статических объектов в запрошенном виртуальном мире.

Игроки записываются от ближнего к дальнему, столько, сколько позволяет `size`.

## Пример

Ранит игроков, до которых достаёт взрыв, но не тех, кто за стеной.

```pawn
stock HurtAround(Float:x, Float:y, Float:z, Float:radius, worldid) {
    new
        players[MAX_PLAYERS],
        count = A3D_GetPlayersInSphere(x, y, z, radius, players, .worldid = worldid, .sight = true),
        Float:health
    ;

    for (new i; i != count; ++i) {
        GetPlayerHealth(players[i], health);
        SetPlayerHealth(players[i], health - 30.0);
    }
}
```

## См. также

- [A3D_GetPlayersInCone](A3D_GetPlayersInCone-ru): Находит игроков внутри конуса — например, в поле зрения охранника или в разлёте дроби, — начиная с ближайших.
- [A3D_GetVehiclesInSphere](A3D_GetVehiclesInSphere-ru): Находит транспорт в пределах расстояния от точки, начиная с ближайшего.
- [A3D_GetActorsInSphere](A3D_GetActorsInSphere-ru): Находит актёров в пределах расстояния от точки, начиная с ближайших.
- [A3D_OverlapSphere](A3D_OverlapSphere-ru): Находит всё, что пересекает сфера.
