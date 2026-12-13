[English](A3D_IsValidRoute) | [Español](A3D_IsValidRoute-es) | [Português](A3D_IsValidRoute-pt-BR) | **Русский**

Существует ли маршрут.

```pawn
native bool:A3D_IsValidRoute(Route:routeid);
```

## Параметры

| Параметр | Описание |
| --- | --- |
| `Route:routeid` | Маршрут, который нужно проверить. |

## Примечания

Маршрут действителен с момента, когда его нашли, до удаления или до выгрузки скрипта, который его нашёл. Id удалённого маршрута может достаться следующему маршруту, поэтому проверять id имеет смысл, только пока скрипт ещё его хранит.

## Пример

```pawn
stock bool:ShowIfValid(playerid, Route:routeid) {
    if (!A3D_IsValidRoute(routeid)) {
        return false;
    }

    return A3D_ShowRouteForPlayer(playerid, routeid);
}
```

## См. также

- [A3D_FindRoute](A3D_FindRoute-ru): Находит лучший маршрут между двумя точками по путям игры.
- [A3D_DestroyRoute](A3D_DestroyRoute-ru): Удаляет маршрут и скрывает его от игроков, которым он показан.
