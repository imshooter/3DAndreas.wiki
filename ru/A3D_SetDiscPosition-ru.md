[English](A3D_SetDiscPosition) | [Español](A3D_SetDiscPosition-es) | [Português](A3D_SetDiscPosition-pt-BR) | **Русский**

Ставит диск. Прогон оставляет каждый диск там, где он остановился.

```pawn
native bool:A3D_SetDiscPosition(DiscTable:tableid, disc, Float:x, Float:y);
```

## Параметры

| Параметр | Описание |
| --- | --- |
| `DiscTable:tableid` | Стол. |
| `disc` | Диск. |
| `Float:x` | Его центр по оси X стола. |
| `Float:y` | Его центр по оси Y. |

## Возвращает

- `true`, если диск поставлен.
- `false`, если нет стола или диска или значение не является числом.

## Примечания

Место не проверяется на пересечение с бортами и другими дисками, поэтому скрипт, ставящий диск вручную, сам держит его на расстоянии от них.

## Пример

Ставит биток туда, куда его поставил игрок, если там нет другого шара.

```pawn
stock bool:PlaceCueBall(DiscTable:tableid, cue, count, Float:x, Float:y, Float:radius) {
    new
        Float:otherX,
        Float:otherY
    ;

    for (new i; i != count; ++i) {
        if (i != cue && A3D_IsDiscOnTable(tableid, i) && A3D_GetDiscPosition(tableid, i, otherX, otherY) && VectorSize(otherX - x, otherY - y, 0.0) < radius * 2.0) {
            return false;
        }
    }
    return A3D_SetDiscPosition(tableid, cue, x, y);
}
```

## См. также

- [A3D_GetDiscPosition](A3D_GetDiscPosition-ru): Где находится диск или куда он упал.
- [A3D_SetDiscOnTable](A3D_SetDiscOnTable-ru): Возвращает диск на стол или убирает его со стола. Прогон убирает диски, упавшие в лузу.
