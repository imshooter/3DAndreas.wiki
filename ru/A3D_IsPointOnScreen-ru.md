[English](A3D_IsPointOnScreen) | [Español](A3D_IsPointOnScreen-es) | [Português](A3D_IsPointOnScreen-pt-BR) | **Русский**

Видна ли точка на экране игрока.

```pawn
native bool:A3D_IsPointOnScreen(playerid, Float:x, Float:y, Float:z, bool:sight = false);
```

## Параметры

| Параметр | Описание | По умолчанию |
| --- | --- | --- |
| `playerid` | Игрок, чей это экран. |  |
| `Float:x` | Точка по оси X. |  |
| `Float:y` | Точка по оси Y. |  |
| `Float:z` | Точка по оси Z. |  |
| `bool:sight` | Должна ли камера её видеть с учётом карты и статических объектов на пути. | `false` |

## Возвращает

- `true`, если точка видна.
- `false`, если нет или игрок ещё не прислал камеру.

## Примечания

Точка видна, если она находится перед камерой и внутри 640 на 448 единиц экрана. С `sight` линия от камеры до точки также должна быть свободна от карты и статических объектов в виртуальном мире игрока.

## Пример

Награждает игрока, который заметил спрятанную посылку.

```pawn
stock CheckPackage(playerid, Float:x, Float:y, Float:z) {
    if (GetPlayerDistanceFromPoint(playerid, x, y, z) > 30.0) {
        return;
    }

    if (!A3D_IsPointOnScreen(playerid, x, y, z, true)) {
        return;
    }

    SendClientMessage(playerid, -1, "You spotted a package.");
}
```

## См. также

- [A3D_WorldToScreen](A3D_WorldToScreen-ru): Находит, где точка мира видна на экране игрока.
- [A3D_IsLineOfSight](A3D_IsLineOfSight-ru): Нет ли ничего между двумя точками.
