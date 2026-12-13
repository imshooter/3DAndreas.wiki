[English](A3D_SetDiscOnTable) | [Español](A3D_SetDiscOnTable-es) | [Português](A3D_SetDiscOnTable-pt-BR) | **Русский**

Возвращает диск на стол или убирает его со стола. Прогон убирает диски, упавшие в лузу.

```pawn
native bool:A3D_SetDiscOnTable(DiscTable:tableid, disc, bool:onTable);
```

## Параметры

| Параметр | Описание |
| --- | --- |
| `DiscTable:tableid` | Стол. |
| `disc` | Диск. |
| `bool:onTable` | Находится ли он на столе. |

## Возвращает

- `true`, если диск существует.
- `false`, если нет стола или диска.

## Примечания

Диск вне стола не движется при прогоне, а другие диски проходят сквозь него.

## Пример

Возвращает биток на его точку после того, как он упал в лузу.

```pawn
stock RespotCueBall(DiscTable:tableid, cue) {
    if (!A3D_IsDiscOnTable(tableid, cue)) {
        A3D_SetDiscOnTable(tableid, cue, true);
        A3D_SetDiscPosition(tableid, cue, -0.5, 0.0);
    }
}
```

## См. также

- [A3D_IsDiscOnTable](A3D_IsDiscOnTable-ru): Находится ли диск на столе.
- [A3D_AddDiscPocket](A3D_AddDiscPocket-ru): Добавляет лузу. Диск, край которого подходит к её центру ближе `radius`, падает в неё и покидает стол.
