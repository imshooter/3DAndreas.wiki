[English](A3D_DestroyDiscTable) | [Español](A3D_DestroyDiscTable-es) | [Português](A3D_DestroyDiscTable-pt-BR) | **Русский**

Удаляет стол с дисками вместе с его бортами, лузами, дисками и шагами.

```pawn
native bool:A3D_DestroyDiscTable(DiscTable:tableid);
```

## Параметры

| Параметр | Описание |
| --- | --- |
| `DiscTable:tableid` | Стол. |

## Возвращает

- `true`, если стол удалён.
- `false`, если стола нет.

## Примечания

Его id может достаться следующему созданному столу. Столы скрипта удаляются при его выгрузке, поэтому гейммоду не нужно удалять свои столы при перезапуске.

## Пример

Удаляет стол закончившейся партии.

```pawn
static
    DiscTable:gTable = INVALID_DISC_TABLE_ID
;

stock EndGame() {
    A3D_DestroyDiscTable(gTable);
    gTable = INVALID_DISC_TABLE_ID;
}
```

## См. также

- [A3D_CreateDiscTable](A3D_CreateDiscTable-ru): Создаёт стол с дисками: круги, которые скользят по плоскости и сталкиваются друг с другом, с бортами и лузами стола, — как бильярдные шары сверху, шайбы или камни для кёрлинга.
- [A3D_IsValidDiscTable](A3D_IsValidDiscTable-ru): Существует ли стол с дисками.
