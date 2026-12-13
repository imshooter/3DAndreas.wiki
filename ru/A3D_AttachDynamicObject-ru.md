[English](A3D_AttachDynamicObject) | [Español](A3D_AttachDynamicObject-es) | [Português](A3D_AttachDynamicObject-pt-BR) | **Русский**

Показывает подвижный физический объект через объект стримера вместо глобального объекта.

Глобальный объект удаляется, и дальше компонент двигает объект стримера.

```pawn
native bool:A3D_AttachDynamicObject(Physic:physicid, objectid);
```

## Параметры

| Параметр | Описание |
| --- | --- |
| `Physic:physicid` | Физический объект, который нужно показать. |
| `objectid` | Объект стримера, который будет за ним следовать. |

## Возвращает

- `true`, если объект стримера теперь следует за ним.
- `false`, если `physicid` — не подвижный физический объект.

## Примечания

Объект стримера можно ограничить виртуальным миром, интерьером или отдельными игроками, а стример отправляет его только ближайшим игрокам. Это подходит для физических объектов во многих мирах и в больших количествах.

Инклуд двигает объект стримера через `@A3D_MoveDynamicObject` — public, который он объявляет, если подключён после `streamer.inc`. Компонент вызывает его в скрипте, создавшем физический объект, поэтому создавайте объект стримера в этом же скрипте.

Глобальный объект физического объекта, если он был, удаляется. Объект стримера компонент никогда не удаляет. Удалите его сами, когда исчезнет физический объект, — например, по id, сохранённому через [A3D_SetExtra](A3D_SetExtra-ru).

## Пример

Мяч, который видят только игроки одного виртуального мира.

```pawn
#include <open.mp>
#include <streamer>
#include <3DAndreas>

#define BALL_STREAMER_OBJECT (0)

stock Physic:CreateWorldBall(Float:x, Float:y, Float:z, worldid) {
    new
        Physic:ball = A3D_CreateSphere(-1, 0.3, x, y, z, 0.5, worldid),
        objectid
    ;

    if (ball == INVALID_PHYSIC_ID) {
        return INVALID_PHYSIC_ID;
    }

    objectid = CreateDynamicObject(1598, x, y, z, 0.0, 0.0, 0.0, worldid);
    A3D_AttachDynamicObject(ball, objectid);
    A3D_SetExtra(ball, BALL_STREAMER_OBJECT, objectid);

    return ball;
}

stock DestroyWorldBall(Physic:ball) {
    DestroyDynamicObject(A3D_GetExtra(ball, BALL_STREAMER_OBJECT));
    A3D_DestroyObject(ball);
}

main() {}
```

## См. также

- [A3D_GetObjectID](A3D_GetObjectID-ru): Глобальный объект, который показывает физический объект.
- [A3D_SetWorld](A3D_SetWorld-ru): Переносит физический объект, статический объект или зону в другой виртуальный мир.
- [A3D_SetSyncError](A3D_SetSyncError-ru): Задаёт, насколько видимый игрокам объект может отойти от тела, прежде чем будет отправлено новое движение.
- [A3D_DestroyObject](A3D_DestroyObject-ru): Удаляет физический объект, статический объект или зону, а также глобальный объект, который его показывает.
