[English](A3D_GetPlayerRoute) | [Español](A3D_GetPlayerRoute-es) | [Português](A3D_GetPlayerRoute-pt-BR) | **Русский**

Маршрут, показанный игроку.

```pawn
native Route:A3D_GetPlayerRoute(playerid);
```

## Параметры

| Параметр | Описание |
| --- | --- |
| `playerid` | Игрок, которого нужно проверить. |

## Возвращает

- Маршрут.
- `INVALID_ROUTE_ID`, если игроку не показан ни один маршрут.

## Примечания

Маршрут может принадлежать другому скрипту. После прибытия игрока маршрут остаётся на экране, пока скрипт его не скроет или не удалит.

## Пример

```pawn
stock bool:IsFollowingRoute(playerid) {
    return A3D_GetPlayerRoute(playerid) != INVALID_ROUTE_ID;
}
```

## См. также

- [A3D_ShowRouteForPlayer](A3D_ShowRouteForPlayer-ru): Показывает маршрут на радаре и карте игрока линией, которая движется вместе с ним.
- [A3D_HideRouteForPlayer](A3D_HideRouteForPlayer-ru): Скрывает маршрут, показанный игроку.
