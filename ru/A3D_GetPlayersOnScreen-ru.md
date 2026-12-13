[English](A3D_GetPlayersOnScreen) | [Español](A3D_GetPlayersOnScreen-es) | [Português](A3D_GetPlayersOnScreen-pt-BR) | **Русский**

Находит игроков на экране игрока в том же виртуальном мире и интерьере, начиная с ближайших.

Игрок измеряется на уровне груди.

```pawn
native A3D_GetPlayersOnScreen(
    playerid,
    players[],
    size = sizeof (players),
    bool:sight = false,
    Float:range = 300.0
);
```

## Параметры

| Параметр | Описание | По умолчанию |
| --- | --- | --- |
| `playerid` | Игрок, чей это экран. |  |
| `players[]` | Найденные игроки. |  |
| `size` | Вместимость `players`. | `sizeof (players)` |
| `bool:sight` | Должна ли камера их видеть с учётом карты и статических объектов на пути. | `false` |
| `Float:range` | Как далеко от камеры искать. | `300.0` |

## Возвращает

- Число записанных игроков.

## Примечания

Игрок виден, когда его грудь находится на экране в пределах `range` от камеры, в том же виртуальном мире и интерьере. Сам смотрящий исключается, как и игроки, которые не заспавнились, мертвы или наблюдают. С `sight` также исключаются игроки, закрытые картой или статическим объектом. Игроки записываются от ближнего к камере к дальнему.

## Пример

Показывает врагов, которых видит игрок, только на его радаре.

```pawn
stock SpotEnemies(playerid) {
    new
        players[MAX_PLAYERS],
        count = A3D_GetPlayersOnScreen(playerid, players, .sight = true, .range = 150.0)
    ;

    for (new i; i != count; ++i) {
        if (GetPlayerTeam(players[i]) == GetPlayerTeam(playerid)) {
            continue;
        }

        SetPlayerMarkerForPlayer(playerid, players[i], 0xFF0000FF);
    }
}
```

## См. также

- [A3D_GetVehiclesOnScreen](A3D_GetVehiclesOnScreen-ru): Находит транспорт на экране игрока в том же виртуальном мире и интерьере, начиная с ближайшего, кроме того, в котором он сидит.
- [A3D_GetActorsOnScreen](A3D_GetActorsOnScreen-ru): Находит актёров на экране игрока в том же виртуальном мире, начиная с ближайших.
- [A3D_GetPlayersInCone](A3D_GetPlayersInCone-ru): Находит игроков внутри конуса — например, в поле зрения охранника или в разлёте дроби, — начиная с ближайших.
