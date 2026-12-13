[English](A3D_WorldToScreen) | [Español](A3D_WorldToScreen-es) | [Português](A3D_WorldToScreen-pt-BR) | **Русский**

Находит, где точка мира видна на экране игрока.

Точка сбоку от экрана получает координаты за его пределами.

```pawn
native bool:A3D_WorldToScreen(playerid, Float:x, Float:y, Float:z, &Float:screenX, &Float:screenY);
```

## Параметры

| Параметр | Описание |
| --- | --- |
| `playerid` | Игрок, чей это экран. |
| `Float:x` | Точка по оси X. |
| `Float:y` | Точка по оси Y. |
| `Float:z` | Точка по оси Z. |
| `&Float:screenX` | Где она видна по горизонтали экрана. |
| `&Float:screenY` | Где она видна по вертикали экрана. |

## Возвращает

- `true`, если точка находится перед камерой.
- `false`, если она позади камеры или игрок ещё не прислал камеру.

## Примечания

Координаты — как у текстдравов: 640 единиц в ширину и 448 в высоту от левого верхнего угла, при любом разрешении игрока. Как они вычисляются по камере, которую присылает клиент, объясняет страница [Экран](Screen-ru).

Точка сбоку или сверху от экрана получает координаты за его пределами, так что стрелка у края может на неё указывать. Точка позади камеры не получает координат, а натив возвращает `false`. Ничего между ними не проверяется, поэтому точку может закрывать стена. Это может проверить [A3D_IsPointOnScreen](A3D_IsPointOnScreen-ru).

## Пример

Держит метку над транспортом на экране игрока.

```pawn
static
    PlayerText:gMark[MAX_PLAYERS] = { INVALID_PLAYER_TEXT_DRAW, ... }
;

forward @Mark_Update(playerid, vehicleid);
public @Mark_Update(playerid, vehicleid) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:screenX,
        Float:screenY
    ;

    GetVehiclePos(vehicleid, x, y, z);

    if (!A3D_WorldToScreen(playerid, x, y, z + 1.5, screenX, screenY)) {
        PlayerTextDrawHide(playerid, gMark[playerid]);

        return 1;
    }

    PlayerTextDrawSetPos(playerid, gMark[playerid], screenX, screenY);
    PlayerTextDrawShow(playerid, gMark[playerid]);

    return 1;
}

stock MarkVehicle(playerid, vehicleid) {
    gMark[playerid] = CreatePlayerTextDraw(playerid, 0.0, 0.0, "V");
    SetTimerEx("@Mark_Update", 100, true, "ii", playerid, vehicleid);
}
```

## См. также

- [A3D_ScreenToWorld](A3D_ScreenToWorld-ru): Находит направление, в котором смотрит точка экрана игрока, от позиции его камеры.
- [A3D_IsPointOnScreen](A3D_IsPointOnScreen-ru): Видна ли точка на экране игрока.
- [A3D_GetPlayersOnScreen](A3D_GetPlayersOnScreen-ru): Находит игроков на экране игрока в том же виртуальном мире и интерьере, начиная с ближайших.
