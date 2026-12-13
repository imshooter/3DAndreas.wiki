[English](A3D_SetCollisions) | [Español](A3D_SetCollisions-es) | [Português](A3D_SetCollisions-pt-BR) | **Русский**

Выбирает, с чем сталкивается подвижный физический объект.

Зоны видят его при любом выборе.

```pawn
native bool:A3D_SetCollisions(Physic:physicid, A3D_COLLIDE:flags);
```

## Параметры

| Параметр | Описание |
| --- | --- |
| `Physic:physicid` | Физический объект, который нужно изменить. |
| `A3D_COLLIDE:flags` | С чем он сталкивается; по умолчанию `A3D_COLLIDE_ALL`. |

## Возвращает

- `true`, если изменено.
- `false`, если `physicid` — не подвижный физический объект.

## Примечания

Два тела сталкиваются, только если каждое сталкивается с тем, чем является другое. Игроки, транспорт, актёры, статические объекты и карта сталкиваются со всем, поэтому решают только флаги подвижного объекта. Два подвижных объекта сталкиваются, если у обоих есть `A3D_COLLIDE_OBJECTS`.

`A3D_COLLIDE_WATER` здесь ни на что не влияет. Объекты никогда не сталкиваются с водой и плавают через [A3D_SetBuoyancy](A3D_SetBuoyancy-ru). Зоны видят объект при любых его флагах. См. [Флаги столкновений](Collision-Flags-ru).

## Пример

Мяч, который проходит сквозь игроков и транспорт, но отскакивает от карты и других мячей.

```pawn
stock Physic:CreateGhostBall(Float:x, Float:y, Float:z) {
    new const
        Physic:ball = A3D_CreateSphere(1598, 0.3, x, y, z, 0.5)
    ;

    A3D_SetCollisions(ball, A3D_COLLIDE_MAP | A3D_COLLIDE_STATIC | A3D_COLLIDE_OBJECTS);

    return ball;
}
```

## См. также

- [A3D_GetCollisions](A3D_GetCollisions-ru): С чем сталкивается подвижный физический объект.
- [A3D_SetCollisionSpeed](A3D_SetCollisionSpeed-ru): Задаёт самый слабый удар подвижного физического объекта, который вызывает `A3D_OnCollided`.
- [A3D_SetWorld](A3D_SetWorld-ru): Переносит физический объект, статический объект или зону в другой виртуальный мир.
