[English](A3D_DestroyRoute) | [Español](A3D_DestroyRoute-es) | [Português](A3D_DestroyRoute-pt-BR) | **Русский**

Удаляет маршрут и скрывает его от игроков, которым он показан.

```pawn
native bool:A3D_DestroyRoute(Route:routeid);
```

## Параметры

| Параметр | Описание |
| --- | --- |
| `Route:routeid` | Маршрут, который нужно удалить. |

## Возвращает

- `true`, если маршрут удалён.
- `false`, если маршрута нет.

## Примечания

Игроки, которым показывался маршрут, перестают его видеть, а его id может достаться следующему найденному маршруту. Скрипт, который хранит id своих маршрутов, должен возвращать их в `INVALID_ROUTE_ID`, когда удаляет маршруты. Маршруты скрипта удаляются при его выгрузке.

## Пример

Забывает маршрут вышедшего игрока.

```pawn
static
    Route:gDelivery[MAX_PLAYERS] = { INVALID_ROUTE_ID, ... }
;

public OnPlayerDisconnect(playerid, reason) {
    A3D_DestroyRoute(gDelivery[playerid]);
    gDelivery[playerid] = INVALID_ROUTE_ID;

    return 1;
}
```

## См. также

- [A3D_FindRoute](A3D_FindRoute-ru): Находит лучший маршрут между двумя точками по путям игры.
- [A3D_IsValidRoute](A3D_IsValidRoute-ru): Существует ли маршрут.
- [A3D_HideRouteForPlayer](A3D_HideRouteForPlayer-ru): Скрывает маршрут, показанный игроку.
