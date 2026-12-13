[English](A3D_GetPosition) | [Español](A3D_GetPosition-es) | [Português](A3D_GetPosition-pt-BR) | **Русский**

Позиция физического объекта.

```pawn
native bool:A3D_GetPosition(Physic:physicid, &Float:x, &Float:y, &Float:z);
```

## Параметры

| Параметр | Описание |
| --- | --- |
| `Physic:physicid` | Физический объект, который нужно прочитать. |
| `&Float:x` | Позиция по оси X. |
| `&Float:y` | Позиция по оси Y. |
| `&Float:z` | Позиция по оси Z. |

## Возвращает

- `true`, если позиция записана.
- `false`, если `physicid` — не физический объект.

## Примечания

Позиция сферы или коробки — это её центр. Позиция объекта в форме модели — это начало координат модели, то же место, где был бы создан объект этой модели.

## Пример

```pawn
stock Float:GetObjectDistance(playerid, Physic:physicid) {
    new
        Float:x,
        Float:y,
        Float:z
    ;

    if (!A3D_GetPosition(physicid, x, y, z)) {
        return -1.0;
    }

    return GetPlayerDistanceFromPoint(playerid, x, y, z);
}
```

## См. также

- [A3D_SetPosition](A3D_SetPosition-ru): Сразу переносит физический объект на новое место.
- [A3D_GetRotation](A3D_GetRotation-ru): Поворот физического объекта в виде поворота объекта.
- [A3D_GetVelocity](A3D_GetVelocity-ru): Скорость подвижного физического объекта.
