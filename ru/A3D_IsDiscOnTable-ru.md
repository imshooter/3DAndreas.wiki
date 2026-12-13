[English](A3D_IsDiscOnTable) | [Español](A3D_IsDiscOnTable-es) | [Português](A3D_IsDiscOnTable-pt-BR) | **Русский**

Находится ли диск на столе.

```pawn
native bool:A3D_IsDiscOnTable(DiscTable:tableid, disc);
```

## Параметры

| Параметр | Описание |
| --- | --- |
| `DiscTable:tableid` | Стол. |
| `disc` | Диск. |

## Возвращает

- `true`, если диск на столе.
- `false`, если он вне стола или нет стола или диска.

## Пример

Считает диски, которые ещё на столе.

```pawn
stock CountDiscsLeft(DiscTable:tableid, count) {
    new
        left
    ;

    for (new i; i != count; ++i) {
        if (A3D_IsDiscOnTable(tableid, i)) {
            ++left;
        }
    }
    return left;
}
```

## См. также

- [A3D_SetDiscOnTable](A3D_SetDiscOnTable-ru): Возвращает диск на стол или убирает его со стола. Прогон убирает диски, упавшие в лузу.
- [A3D_AddDiscPocket](A3D_AddDiscPocket-ru): Добавляет лузу. Диск, край которого подходит к её центру ближе `radius`, падает в неё и покидает стол.
