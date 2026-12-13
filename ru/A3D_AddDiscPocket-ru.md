[English](A3D_AddDiscPocket) | [Español](A3D_AddDiscPocket-es) | [Português](A3D_AddDiscPocket-pt-BR) | **Русский**

Добавляет лузу. Диск, край которого подходит к её центру ближе `radius`, падает в неё и покидает стол.

```pawn
native A3D_AddDiscPocket(DiscTable:tableid, Float:x, Float:y, Float:radius);
```

## Параметры

| Параметр | Описание |
| --- | --- |
| `DiscTable:tableid` | Стол. |
| `Float:x` | Центр по оси X стола. |
| `Float:y` | Центр по оси Y. |
| `Float:radius` | Насколько близко к центру должен подойти край диска, чтобы он упал. |

## Возвращает

- Номер лузы, начиная с `0`.
- `-1`, если стола нет, значение не является числом или радиус отрицательный.

## Примечания

Упавший диск остаётся там, где его край достиг лузы, вне стола, а его последний шаг — `A3D_DISC_STEP_POCKET`. [A3D_SetDiscOnTable](A3D_SetDiscOnTable-ru) возвращает его на стол.

## Пример

Шесть луз — по углам и посередине длинных сторон — для бортов из [A3D_AddDiscWall](A3D_AddDiscWall-ru).

```pawn
stock AddPockets(DiscTable:tableid, Float:halfLength, Float:halfWidth, Float:radius) {
    for (new i; i != 3; ++i) {
        A3D_AddDiscPocket(tableid, halfLength * float(i - 1), -halfWidth, radius);
        A3D_AddDiscPocket(tableid, halfLength * float(i - 1), halfWidth, radius);
    }
}
```

## См. также

- [A3D_AddDiscWall](A3D_AddDiscWall-ru): Добавляет борт от одной точки до другой. Диски отскакивают от обеих его сторон и от концов.
- [A3D_IsDiscOnTable](A3D_IsDiscOnTable-ru): Находится ли диск на столе.
