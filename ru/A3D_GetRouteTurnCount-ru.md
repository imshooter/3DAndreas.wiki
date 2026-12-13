[English](A3D_GetRouteTurnCount) | [Español](A3D_GetRouteTurnCount-es) | [Português](A3D_GetRouteTurnCount-pt-BR) | **Русский**

Число поворотов маршрута.

```pawn
native A3D_GetRouteTurnCount(Route:routeid);
```

## Параметры

| Параметр | Описание |
| --- | --- |
| `Route:routeid` | Маршрут, который нужно прочитать. |

## Возвращает

- Число поворотов.
- `0`, если маршрута нет.

## Примечания

Считаются только повороты на перекрёстках, где водитель выбирает путь. Дорога, которая изгибается между перекрёстками, поворотов не даёт. У маршрута в несколько километров их около десяти.

## Пример

```pawn
stock PrintTurns(Route:routeid) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:distance,
        A3D_TURN:turn
    ;

    for (new index, count = A3D_GetRouteTurnCount(routeid); index != count; ++index) {
        turn = A3D_GetRouteTurn(routeid, index, x, y, z, distance);
        printf("after %.0f metres, turn %i", distance, _:turn);
    }
}
```

## См. также

- [A3D_GetRouteTurn](A3D_GetRouteTurn-ru): Читает поворот маршрута на перекрёстке, где сходится больше двух путей.
- [A3D_GetRouteProgress](A3D_GetRouteProgress-ru): Находит, где точка находится на маршруте: сколько осталось, как далеко она от маршрута и какой следующий поворот.
