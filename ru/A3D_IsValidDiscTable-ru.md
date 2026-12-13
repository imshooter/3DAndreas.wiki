[English](A3D_IsValidDiscTable) | [Español](A3D_IsValidDiscTable-es) | [Português](A3D_IsValidDiscTable-pt-BR) | **Русский**

Существует ли стол с дисками.

```pawn
native bool:A3D_IsValidDiscTable(DiscTable:tableid);
```

## Параметры

| Параметр | Описание |
| --- | --- |
| `DiscTable:tableid` | Стол. |

## Возвращает

- `true`, если стол существует.
- `false`, если стола нет.

## Пример

Создаёт стол, когда он понадобится в первый раз.

```pawn
static
    DiscTable:gTable = INVALID_DISC_TABLE_ID
;

stock DiscTable:GetGameTable() {
    if (!A3D_IsValidDiscTable(gTable)) {
        gTable = A3D_CreateDiscTable();
    }
    return gTable;
}
```

## См. также

- [A3D_CreateDiscTable](A3D_CreateDiscTable-ru): Создаёт стол с дисками: круги, которые скользят по плоскости и сталкиваются друг с другом, с бортами и лузами стола, — как бильярдные шары сверху, шайбы или камни для кёрлинга.
- [A3D_DestroyDiscTable](A3D_DestroyDiscTable-ru): Удаляет стол с дисками вместе с его бортами, лузами, дисками и шагами.
