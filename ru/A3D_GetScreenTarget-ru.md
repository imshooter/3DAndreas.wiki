[English](A3D_GetScreenTarget) | [Español](A3D_GetScreenTarget-es) | [Português](A3D_GetScreenTarget-pt-BR) | **Русский**

Находит, что видно в точке экрана игрока, — например, место, по которому он кликнул в сетке текстдравов.

В самого игрока и транспорт, в котором он сидит, луч никогда не попадает.

```pawn
native bool:A3D_GetScreenTarget(
    playerid,
    Float:screenX,
    Float:screenY,
    &Float:x,
    &Float:y,
    &Float:z,
    &A3D_HIT:type = A3D_HIT_MAP,
    &hitid = 0,
    &material = 0,
    Float:range = 100.0,
    A3D_COLLIDE:flags = A3D_COLLIDE_ALL
);
```

## Параметры

| Параметр | Описание | По умолчанию |
| --- | --- | --- |
| `playerid` | Игрок, чей это экран. |  |
| `Float:screenX` | Точка по горизонтали экрана. |  |
| `Float:screenY` | Точка по вертикали экрана. |  |
| `&Float:x` | Видимая точка по оси X. |  |
| `&Float:y` | Видимая точка по оси Y. |  |
| `&Float:z` | Видимая точка по оси Z. |  |
| `&A3D_HIT:type` | Что видно. | `A3D_HIT_MAP` |
| `&hitid` | Модель объекта карты или физический объект, статический объект, игрок, транспорт или актёр. | `0` |
| `&material` | Видимая поверхность игры. | `0` |
| `Float:range` | Как далеко смотреть. | `100.0` |
| `A3D_COLLIDE:flags` | Что может быть видно. | `A3D_COLLIDE_ALL` |

## Возвращает

- `true`, если там что-то видно в пределах `range`.
- `false`, если ничего нет или игрок ещё не прислал камеру.

## Примечания

Луч начинается у камеры и проходит через точку экрана. В самого игрока и его транспорт он не попадает. Всё остальное — как в [A3D_RayCast](A3D_RayCast-ru).

Текстдрав, по которому кликнул игрок, не даёт позиции — только то, какой это был текстдрав. Сетка кликабельных текстдравов превращает каждый клик в точку экрана, а этот натив превращает эту точку в место в мире.

## Пример

Авиаудар по месту, по которому кликнул игрок, в сетке из шести клеток.

```pawn
static
    PlayerText:gCells[MAX_PLAYERS][6]
;

stock ShowStrikeGrid(playerid) {
    for (new i; i != 6; ++i) {
        gCells[playerid][i] = CreatePlayerTextDraw(
            playerid,
            106.7 + float(i % 3) * 213.3,
            112.0 + float(i / 3) * 224.0,
            "+"
        );
        PlayerTextDrawTextSize(playerid, gCells[playerid][i], 40.0, 40.0);
        PlayerTextDrawSetSelectable(playerid, gCells[playerid][i], true);
        PlayerTextDrawShow(playerid, gCells[playerid][i]);
    }

    SelectTextDraw(playerid, 0xFF0000FF);
}

public OnPlayerClickPlayerTextDraw(playerid, PlayerText:playertextid) {
    new
        Float:x,
        Float:y,
        Float:z,
        A3D_HIT:type,
        hitid,
        material
    ;

    for (new i; i != 6; ++i) {
        if (gCells[playerid][i] != playertextid) {
            continue;
        }

        if (A3D_GetScreenTarget(
            playerid,
            106.7 + float(i % 3) * 213.3,
            112.0 + float(i / 3) * 224.0,

            x,
            y,
            z,

            type,
            hitid,
            material,
            300.0
        )) {
            CreateExplosion(x, y, z, 7, 10.0);
        }

        return 1;
    }

    return 0;
}
```

## См. также

- [A3D_ScreenToWorld](A3D_ScreenToWorld-ru): Находит направление, в котором смотрит точка экрана игрока, от позиции его камеры.
- [A3D_GetPlayerTarget](A3D_GetPlayerTarget-ru): Находит, на что смотрит игрок, по его камере.
- [A3D_RayCast](A3D_RayCast-ru): Находит первое, во что попадает отрезок между двумя точками.
