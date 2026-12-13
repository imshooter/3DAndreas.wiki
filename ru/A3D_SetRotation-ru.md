[English](A3D_SetRotation) | [Español](A3D_SetRotation-es) | [Português](A3D_SetRotation-pt-BR) | **Русский**

Сразу поворачивает физический объект в новое положение.

Физические объекты, лежащие на нём, просыпаются и падают.

```pawn
native bool:A3D_SetRotation(Physic:physicid, Float:rx, Float:ry, Float:rz);
```

## Параметры

| Параметр | Описание |
| --- | --- |
| `Physic:physicid` | Физический объект, который нужно повернуть. |
| `Float:rx` | Поворот по оси X. |
| `Float:ry` | Поворот по оси Y. |
| `Float:rz` | Поворот по оси Z. |

## Возвращает

- `true`, если повёрнут.
- `false`, если `physicid` — не физический объект.

## Примечания

Поворот — как у `SetObjectRot`, в градусах. Объект поворачивается сразу, и игроки сразу видят его повёрнутым. Вращение сохраняется, а подвижный объект просыпается.

## Пример

Снова ставит упавший ящик вертикально.

```pawn
stock StandUp(Physic:crate) {
    new
        Float:rx,
        Float:ry,
        Float:rz
    ;

    A3D_GetRotation(crate, rx, ry, rz);
    A3D_SetRotation(crate, 0.0, 0.0, rz);
}
```

## См. также

- [A3D_GetRotation](A3D_GetRotation-ru): Поворот физического объекта в виде поворота объекта.
- [A3D_SetPosition](A3D_SetPosition-ru): Сразу переносит физический объект на новое место.
- [A3D_GetSurfaceRotation](A3D_GetSurfaceRotation-ru): Находит поворот, который ставит объект на поверхность, — например, ящик на склон.
