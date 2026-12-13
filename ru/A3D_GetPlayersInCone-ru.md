[English](A3D_GetPlayersInCone) | [Español](A3D_GetPlayersInCone-es) | [Português](A3D_GetPlayersInCone-pt-BR) | **Русский**

Находит игроков внутри конуса — например, в поле зрения охранника или в разлёте дроби, — начиная с ближайших.

Игрок измеряется на уровне груди. С `sight` игрок за картой или статическим объектом исключается.

```pawn
native A3D_GetPlayersInCone(
    Float:x,
    Float:y,
    Float:z,
    Float:directionX,
    Float:directionY,
    Float:directionZ,
    Float:angle,
    Float:range,
    players[],
    size = sizeof (players),
    worldid = -1,
    interiorid = -1,
    bool:sight = false,
    exceptid = INVALID_PLAYER_ID
);
```

## Параметры

| Параметр | Описание | По умолчанию |
| --- | --- | --- |
| `Float:x` | Вершина конуса по оси X. |  |
| `Float:y` | Вершина по оси Y. |  |
| `Float:z` | Вершина по оси Z. |  |
| `Float:directionX` | Направление конуса по оси X. |  |
| `Float:directionY` | Направление по оси Y. |  |
| `Float:directionZ` | Направление по оси Z. |  |
| `Float:angle` | Угол между направлением и боковой стороной конуса, в градусах. |  |
| `Float:range` | Длина конуса. |  |
| `players[]` | Найденные игроки. |  |
| `size` | Вместимость `players`. | `sizeof (players)` |
| `worldid` | Виртуальный мир игроков или `-1` для любого. | `-1` |
| `interiorid` | Интерьер игроков или `-1` для любого. | `-1` |
| `bool:sight` | Должна ли вершина видеть игрока. | `false` |
| `exceptid` | Игрок, которого нужно исключить, — например, тот, кто смотрит. | `INVALID_PLAYER_ID` |

## Возвращает

- Число записанных игроков.

## Примечания

Конус раскрывается от вершины вдоль направления, длина которого не важна. `angle` — это угол между направлением и боковой стороной конуса, поэтому `10.0` даёт конус шириной 20 градусов. Игрок внутри, если его грудь лежит в конусе и не дальше `range` от вершины.

Игроки записываются от ближнего к дальнему. `exceptid` исключает одного игрока — обычно того, кто стоит в вершине.

## Пример

Находит, кого задевает выстрел из дробовика вдоль камеры стрелка.

```pawn
stock GetShotgunTargets(playerid, targets[], size = sizeof (targets)) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:frontX,
        Float:frontY,
        Float:frontZ
    ;

    GetPlayerCameraPos(playerid, x, y, z);
    GetPlayerCameraFrontVector(playerid, frontX, frontY, frontZ);

    return A3D_GetPlayersInCone(
        x,
        y,
        z,

        frontX,
        frontY,
        frontZ,

        8.0,
        20.0,
        targets,
        size,
        GetPlayerVirtualWorld(playerid),
        GetPlayerInterior(playerid),
        true,
        playerid
    );
}
```

## См. также

- [A3D_GetPlayersInSphere](A3D_GetPlayersInSphere-ru): Находит игроков в пределах расстояния от точки, начиная с ближайших.
- [A3D_GetActorsInCone](A3D_GetActorsInCone-ru): Находит актёров внутри конуса — например, в поле зрения охранника, — начиная с ближайших.
- [A3D_IsLineOfSight](A3D_IsLineOfSight-ru): Нет ли ничего между двумя точками.
