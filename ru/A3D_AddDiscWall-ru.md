[English](A3D_AddDiscWall) | [Español](A3D_AddDiscWall-es) | [Português](A3D_AddDiscWall-pt-BR) | **Русский**

Добавляет борт от одной точки до другой. Диски отскакивают от обеих его сторон и от концов.

```pawn
native A3D_AddDiscWall(
    DiscTable:tableid,
    Float:fromX,
    Float:fromY,
    Float:toX,
    Float:toY,
    Float:bounce = 0.8,
    Float:keep = 0.95
);
```

## Параметры

| Параметр | Описание | По умолчанию |
| --- | --- | --- |
| `DiscTable:tableid` | Стол. | |
| `Float:fromX` | Один конец по оси X стола. | |
| `Float:fromY` | Один конец по оси Y. | |
| `Float:toX` | Другой конец по оси X. | |
| `Float:toY` | Другой конец по оси Y. | |
| `Float:bounce` | Доля скорости в сторону борта, которая возвращается. | `0.8` |
| `Float:keep` | Доля скорости вдоль борта, которая сохраняется. | `0.95` |

## Возвращает

- Номер борта, начиная с `0`.
- `-1`, если стола нет или значение не является числом.

## Примечания

У борта нет толщины, поэтому диск касается его краем с любой стороны. Концы борта — скруглённые углы, как носики бортов у луз бильярдного стола.

## Пример

Шесть бортов вокруг стола с промежутками по углам и посередине длинных сторон для луз.

```pawn
stock AddCushions(DiscTable:tableid, Float:halfLength, Float:halfWidth, Float:gap) {
    A3D_AddDiscWall(tableid, -halfLength + gap, -halfWidth, -gap, -halfWidth);
    A3D_AddDiscWall(tableid, gap, -halfWidth, halfLength - gap, -halfWidth);
    A3D_AddDiscWall(tableid, -halfLength + gap, halfWidth, -gap, halfWidth);
    A3D_AddDiscWall(tableid, gap, halfWidth, halfLength - gap, halfWidth);
    A3D_AddDiscWall(tableid, -halfLength, -halfWidth + gap, -halfLength, halfWidth - gap);
    A3D_AddDiscWall(tableid, halfLength, -halfWidth + gap, halfLength, halfWidth - gap);
}
```

## См. также

- [A3D_AddDiscPocket](A3D_AddDiscPocket-ru): Добавляет лузу. Диск, край которого подходит к её центру ближе `radius`, падает в неё и покидает стол.
- [A3D_CreateDiscTable](A3D_CreateDiscTable-ru): Создаёт стол с дисками: круги, которые скользят по плоскости и сталкиваются друг с другом, с бортами и лузами стола, — как бильярдные шары сверху, шайбы или камни для кёрлинга.
