[English](A3D_GetActorsOnScreen) | [Español](A3D_GetActorsOnScreen-es) | [Português](A3D_GetActorsOnScreen-pt-BR) | **Русский**

Находит актёров на экране игрока в том же виртуальном мире, начиная с ближайших.

```pawn
native A3D_GetActorsOnScreen(
    playerid,
    actors[],
    size = sizeof (actors),
    bool:sight = false,
    Float:range = 300.0
);
```

## Параметры

| Параметр | Описание | По умолчанию |
| --- | --- | --- |
| `playerid` | Игрок, чей это экран. |  |
| `actors[]` | Найденные актёры. |  |
| `size` | Вместимость `actors`. | `sizeof (actors)` |
| `bool:sight` | Должна ли камера их видеть с учётом карты и статических объектов на пути. | `false` |
| `Float:range` | Как далеко от камеры искать. | `300.0` |

## Возвращает

- Число записанных актёров.

## Примечания

Актёр виден, когда его грудь находится на экране в пределах `range` от камеры, в том же виртуальном мире. У актёров нет интерьера. С `sight` также исключаются актёры, закрытые картой или статическим объектом.

## Пример

Актёры, на которых смотрит игрок, поворачиваются к нему.

```pawn
stock FaceViewer(playerid) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:actorX,
        Float:actorY,
        Float:actorZ,
        actors[8],
        count = A3D_GetActorsOnScreen(playerid, actors, .sight = true, .range = 20.0)
    ;

    GetPlayerPos(playerid, x, y, z);

    for (new i; i != count; ++i) {
        GetActorPos(actors[i], actorX, actorY, actorZ);
        SetActorFacingAngle(actors[i], atan2(actorX - x, y - actorY));
    }
}
```

## См. также

- [A3D_GetPlayersOnScreen](A3D_GetPlayersOnScreen-ru): Находит игроков на экране игрока в том же виртуальном мире и интерьере, начиная с ближайших.
- [A3D_GetActorsInCone](A3D_GetActorsInCone-ru): Находит актёров внутри конуса — например, в поле зрения охранника, — начиная с ближайших.
