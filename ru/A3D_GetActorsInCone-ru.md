[English](A3D_GetActorsInCone) | [Español](A3D_GetActorsInCone-es) | [Português](A3D_GetActorsInCone-pt-BR) | **Русский**

Находит актёров внутри конуса — например, в поле зрения охранника, — начиная с ближайших.

Актёр измеряется на уровне груди.

```pawn
native A3D_GetActorsInCone(
    Float:x,
    Float:y,
    Float:z,
    Float:directionX,
    Float:directionY,
    Float:directionZ,
    Float:angle,
    Float:range,
    actors[],
    size = sizeof (actors),
    worldid = -1,
    bool:sight = false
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
| `actors[]` | Найденные актёры. |  |
| `size` | Вместимость `actors`. | `sizeof (actors)` |
| `worldid` | Виртуальный мир актёров или `-1` для любого. | `-1` |
| `bool:sight` | Должна ли вершина их видеть с учётом карты и статических объектов на пути. | `false` |

## Возвращает

- Число записанных актёров.

## Примечания

Конус работает так же, как в [A3D_GetPlayersInCone](A3D_GetPlayersInCone-ru), с измерением по груди каждого актёра.

## Пример

Проверяет, стоит ли игрок перед продавцом, с точки зрения игрока.

```pawn
stock bool:IsFacingShopkeeper(playerid, actorid) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:angle,
        actors[4],
        count
    ;

    GetPlayerPos(playerid, x, y, z);
    GetPlayerFacingAngle(playerid, angle);
    count = A3D_GetActorsInCone(
        x,
        y,
        z + 0.5,

        -floatsin(angle, degrees),
        floatcos(angle, degrees),
        0.0,
        30.0,
        4.0,
        actors,

        .worldid = GetPlayerVirtualWorld(playerid),
        .sight = true
    );

    for (new i; i != count; ++i) {
        if (actors[i] == actorid) {
            return true;
        }
    }

    return false;
}
```

## См. также

- [A3D_GetActorsInSphere](A3D_GetActorsInSphere-ru): Находит актёров в пределах расстояния от точки, начиная с ближайших.
- [A3D_GetPlayersInCone](A3D_GetPlayersInCone-ru): Находит игроков внутри конуса — например, в поле зрения охранника или в разлёте дроби, — начиная с ближайших.
