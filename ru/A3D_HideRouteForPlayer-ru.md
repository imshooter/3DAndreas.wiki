[English](A3D_HideRouteForPlayer) | [Español](A3D_HideRouteForPlayer-es) | [Português](A3D_HideRouteForPlayer-pt-BR) | **Русский**

Скрывает маршрут, показанный игроку.

```pawn
native bool:A3D_HideRouteForPlayer(playerid);
```

## Параметры

| Параметр | Описание |
| --- | --- |
| `playerid` | Игрок, от которого его скрыть. |

## Возвращает

- `true`, если маршрут скрыт.
- `false`, если игроку не показан ни один маршрут.

## Примечания

Сам маршрут сохраняется, и его можно показать снова. Удаление маршрута скрывает его от всех, кому он показан.

## Пример

```pawn
public OnPlayerCommandText(playerid, cmdtext[]) {
    if (strcmp(cmdtext, "/hideroute", true) == 0) {
        A3D_HideRouteForPlayer(playerid);

        return 1;
    }

    return 0;
}
```

## См. также

- [A3D_ShowRouteForPlayer](A3D_ShowRouteForPlayer-ru): Показывает маршрут на радаре и карте игрока линией, которая движется вместе с ним.
- [A3D_DestroyRoute](A3D_DestroyRoute-ru): Удаляет маршрут и скрывает его от игроков, которым он показан.
