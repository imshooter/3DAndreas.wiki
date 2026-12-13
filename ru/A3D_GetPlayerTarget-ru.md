[English](A3D_GetPlayerTarget) | [Español](A3D_GetPlayerTarget-es) | [Português](A3D_GetPlayerTarget-pt-BR) | **Русский**

Находит, на что смотрит игрок, по его камере.

Читает камеру, которую клиент прислал последней. В самого игрока и транспорт, в котором он сидит, луч никогда не попадает.

```pawn
native bool:A3D_GetPlayerTarget(
    playerid,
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
| `playerid` | Игрок, который смотрит. |  |
| `&Float:x` | Точка взгляда по оси X. |  |
| `&Float:y` | Точка взгляда по оси Y. |  |
| `&Float:z` | Точка взгляда по оси Z. |  |
| `&A3D_HIT:type` | На что он смотрит. | `A3D_HIT_MAP` |
| `&hitid` | Модель объекта карты или физический объект, статический объект, игрок, транспорт или актёр, на которого смотрят. | `0` |
| `&material` | Поверхность игры, на которую смотрят; см. `A3D_GetMaterialName`. | `0` |
| `Float:range` | Как далеко смотреть. | `100.0` |
| `A3D_COLLIDE:flags` | На что можно смотреть. | `A3D_COLLIDE_ALL` |

## Возвращает

- `true`, если в пределах `range` есть то, на что он смотрит.
- `false`, если нет, или игрок не подключён, или ещё не прислал камеру.

## Примечания

Луч начинается у камеры игрока и идёт в её направлении — так, как клиент прислал их последний раз. В самого игрока и его транспорт луч не попадает, поэтому камера за спиной игрока смотрит мимо него.

Клиент присылает камеру, пока игрок пешком. Боты из компонента NPC не присылают её вовсе, а игрок, который только что появился, может ещё не успеть её прислать. В обоих случаях возвращается `false`. Откуда берутся данные камеры, объясняет страница [Экран](Screen-ru).

## Пример

Толкает физический объект, на который смотрит игрок, если он рядом.

```pawn
public OnPlayerKeyStateChange(playerid, KEY:newkeys, KEY:oldkeys) {
    if (!(newkeys & KEY_YES)) {
        return 1;
    }

    new
        Float:x,
        Float:y,
        Float:z,
        A3D_HIT:type,
        hitid,
        material
    ;

    if (!A3D_GetPlayerTarget(playerid, x, y, z, type, hitid, material, 4.0)) {
        return 1;
    }

    if (type != A3D_HIT_OBJECT) {
        return 1;
    }

    A3D_ApplyImpulse(Physic:hitid, 0.0, 0.0, 30.0);

    return 1;
}
```

## См. также

- [A3D_GetScreenTarget](A3D_GetScreenTarget-ru): Находит, что видно в точке экрана игрока, — например, место, по которому он кликнул в сетке текстдравов.
- [A3D_RayCast](A3D_RayCast-ru): Находит первое, во что попадает отрезок между двумя точками.
- [A3D_WorldToScreen](A3D_WorldToScreen-ru): Находит, где точка мира видна на экране игрока.
