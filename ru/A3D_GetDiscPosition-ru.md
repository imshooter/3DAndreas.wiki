[English](A3D_GetDiscPosition) | [Español](A3D_GetDiscPosition-es) | [Português](A3D_GetDiscPosition-pt-BR) | **Русский**

Где находится диск или куда он упал.

```pawn
native bool:A3D_GetDiscPosition(DiscTable:tableid, disc, &Float:x, &Float:y);
```

## Параметры

| Параметр | Описание |
| --- | --- |
| `DiscTable:tableid` | Стол. |
| `disc` | Диск. |
| `&Float:x` | Его центр по оси X стола. |
| `&Float:y` | Его центр по оси Y. |

## Возвращает

- `true`, если диск существует.
- `false`, если нет стола или диска.

## Пример

Ставит объект диска туда, где находится диск, на столе, центр которого в мире находится в `tableX`, `tableY`.

```pawn
stock ShowDisc(objectid, DiscTable:tableid, disc, Float:tableX, Float:tableY, Float:z) {
    new
        Float:x,
        Float:y
    ;

    if (A3D_GetDiscPosition(tableid, disc, x, y)) {
        SetObjectPos(objectid, tableX + x, tableY + y, z);
    }
}
```

## См. также

- [A3D_SetDiscPosition](A3D_SetDiscPosition-ru): Ставит диск. Прогон оставляет каждый диск там, где он остановился.
- [A3D_GetDiscStep](A3D_GetDiscStep-ru): Шаг последнего прогона.
