[English](Collision-Flags) | [Español](Collision-Flags-es) | [Português](Collision-Flags-pt-BR) | **Русский**

Флаги `A3D_COLLIDE` выбирают, какие виды тел видит запрос и с какими сталкивается подвижный объект.

| Флаг | Значение | Тела |
| --- | --- | --- |
| `A3D_COLLIDE_MAP` | `1` | Объекты карты игры |
| `A3D_COLLIDE_OBJECTS` | `2` | Подвижные физические объекты |
| `A3D_COLLIDE_STATIC` | `4` | Статические объекты |
| `A3D_COLLIDE_PLAYERS` | `8` | Пешие игроки |
| `A3D_COLLIDE_VEHICLES` | `16` | Транспорт |
| `A3D_COLLIDE_WATER` | `32` | Поверхность воды, только для запросов |
| `A3D_COLLIDE_ACTORS` | `64` | Актёры |
| `A3D_COLLIDE_ALL` | `95` | Все виды тел, кроме воды |

Флаги объединяются через `|`, а убрать один из набора можно через `& ~`:

```pawn
new const
    A3D_COLLIDE:sight = A3D_COLLIDE_MAP | A3D_COLLIDE_STATIC | A3D_COLLIDE_VEHICLES
;
new const
    A3D_COLLIDE:noPlayers = A3D_COLLIDE_ALL & ~A3D_COLLIDE_PLAYERS
;
new const
    A3D_COLLIDE:wet = A3D_COLLIDE_ALL | A3D_COLLIDE_WATER
;
```

## В запросах

Каждый запрос с параметром `flags` видит только указанные в нём тела. Лучи, протяжки и пересечения по умолчанию используют `A3D_COLLIDE_ALL`. [A3D_IsLineOfSight](A3D_IsLineOfSight-ru) и [A3D_FindGround](A3D_FindGround-ru) по умолчанию используют `A3D_COLLIDE_MAP | A3D_COLLIDE_STATIC`. С `A3D_COLLIDE_WATER` лучи, протяжки и проверки видимости останавливаются на воде. См. [Запросы к миру](World-Queries-ru).

## У подвижных объектов

[A3D_SetCollisions](A3D_SetCollisions-ru) выбирает, с чем сталкивается подвижный объект, по умолчанию `A3D_COLLIDE_ALL`. Флаг воды здесь ни на что не влияет: объекты плавают через [A3D_SetBuoyancy](A3D_SetBuoyancy-ru). Два подвижных объекта сталкиваются, только если у обоих есть `A3D_COLLIDE_OBJECTS`.
