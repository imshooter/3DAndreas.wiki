[English](A3D_ScreenToWorld) | [Español](A3D_ScreenToWorld-es) | [Português](A3D_ScreenToWorld-pt-BR) | **Русский**

Находит направление, в котором смотрит точка экрана игрока, от позиции его камеры.

```pawn
native bool:A3D_ScreenToWorld(
    playerid,
    Float:screenX,
    Float:screenY,
    &Float:directionX,
    &Float:directionY,
    &Float:directionZ
);
```

## Параметры

| Параметр | Описание |
| --- | --- |
| `playerid` | Игрок, чей это экран. |
| `Float:screenX` | Точка по горизонтали экрана. |
| `Float:screenY` | Точка по вертикали экрана. |
| `&Float:directionX` | Направление по оси X длиной один метр. |
| `&Float:directionY` | Направление по оси Y. |
| `&Float:directionZ` | Направление по оси Z. |

## Возвращает

- `true`, если направление записано.
- `false`, если игрок ещё не прислал камеру.

## Примечания

Направление начинается у камеры игрока, которую даёт `GetPlayerCameraPos`. Центр экрана, `320.0` и `224.0`, даёт направление взгляда камеры. Точка вне экрана даёт направление вне поля зрения.

[A3D_GetScreenTarget](A3D_GetScreenTarget-ru) идёт по направлению до того, что встретит. Этот натив даёт само направление для других целей — например, для протяжки или броска.

## Пример

Бросает мяч в сторону точки экрана.

```pawn
stock ThrowTowards(playerid, Float:screenX, Float:screenY) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:directionX,
        Float:directionY,
        Float:directionZ,
        Physic:ball
    ;

    if (!A3D_ScreenToWorld(playerid, screenX, screenY, directionX, directionY, directionZ)) {
        return;
    }

    GetPlayerPos(playerid, x, y, z);
    ball = A3D_CreateSphere(
        1598,
        0.3,

        x + directionX,
        y + directionY,
        z + 0.6,

        0.5,
        GetPlayerVirtualWorld(playerid)
    );
    A3D_SetVelocity(ball, directionX * 15.0, directionY * 15.0, directionZ * 15.0);
}
```

## См. также

- [A3D_GetScreenTarget](A3D_GetScreenTarget-ru): Находит, что видно в точке экрана игрока, — например, место, по которому он кликнул в сетке текстдравов.
- [A3D_WorldToScreen](A3D_WorldToScreen-ru): Находит, где точка мира видна на экране игрока.
