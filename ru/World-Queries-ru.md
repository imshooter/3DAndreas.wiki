[English](World-Queries) | [Español](World-Queries-es) | [Português](World-Queries-pt-BR) | **Русский**

Запросы задают миру вопрос и сразу получают ответ — прямо внутри натива. Они видят те же тела, что и симуляция: карту, физические объекты, статические объекты, пеших игроков, транспорт и актёров.

| Вопрос | Нативы |
| --- | --- |
| Во что попадает отрезок? | [A3D_RayCast](A3D_RayCast-ru), [A3D_RayCastNormal](A3D_RayCastNormal-ru), [A3D_RayCastAll](A3D_RayCastAll-ru) |
| Свободен ли путь? | [A3D_IsLineOfSight](A3D_IsLineOfSight-ru) |
| Где земля? | [A3D_FindGround](A3D_FindGround-ru), [A3D_FindRandomPoint](A3D_FindRandomPoint-ru) |
| Где остановится что-то, у чего есть размер? | [A3D_SweepSphere](A3D_SweepSphere-ru), [A3D_SweepModel](A3D_SweepModel-ru), [A3D_PredictTrajectory](A3D_PredictTrajectory-ru) |
| Как предмет ляжет на землю? | [A3D_GetModelRestRotation](A3D_GetModelRestRotation-ru), [A3D_GetModelVisualBox](A3D_GetModelVisualBox-ru), [A3D_SweepModel](A3D_SweepModel-ru) |
| Что находится внутри фигуры? | [A3D_OverlapSphere](A3D_OverlapSphere-ru), [A3D_OverlapBox](A3D_OverlapBox-ru), [A3D_OverlapModel](A3D_OverlapModel-ru), [A3D_IsModelColliding](A3D_IsModelColliding-ru) |
| Кто рядом? | [A3D_GetPlayersInSphere](A3D_GetPlayersInSphere-ru), [A3D_GetPlayersInCone](A3D_GetPlayersInCone-ru), [A3D_GetVehiclesInSphere](A3D_GetVehiclesInSphere-ru), [A3D_GetActorsInSphere](A3D_GetActorsInSphere-ru), [A3D_GetActorsInCone](A3D_GetActorsInCone-ru) |
| На что смотрит игрок? | [A3D_GetPlayerTarget](A3D_GetPlayerTarget-ru), [A3D_GetScreenTarget](A3D_GetScreenTarget-ru) |
| Находится ли точка внутри карты? | [A3D_IsPointInsideMap](A3D_IsPointInsideMap-ru) |

## Во что может попасть запрос

`flags` выбирает, какие виды тел видит запрос. См. [Флаги столкновений](Collision-Flags-ru).

- Лучи, протяжки и пересечения по умолчанию видят `A3D_COLLIDE_ALL`: карту, физические объекты, статические объекты, игроков, транспорт и актёров.
- [A3D_IsLineOfSight](A3D_IsLineOfSight-ru) и [A3D_FindGround](A3D_FindGround-ru) по умолчанию видят карту и статические объекты.
- Вода учитывается только с `A3D_COLLIDE_WATER`. Тогда лучи останавливаются на её поверхности, а без него доходят до дна.

`worldid` выбирает виртуальный мир. `-1` видит тела всех миров. Мир видит свои тела и тела всех миров, но не видит объекты карты, удалённые в нём через [A3D_RemoveBuilding](A3D_RemoveBuilding-ru).

## Как происходит попадание в тела

- Коллизия игры односторонняя, поэтому в грани карты можно попасть с обеих сторон. Луч изнутри здания упирается в его стены.
- Сферы, коробки, капсулы и коробки транспорта сплошные. Луч, который начинается внутри такого тела, выходит из него, не замечая его. Поэтому луч можно начать в позиции игрока, не попав в самого игрока. Пересечения находят такие тела всякий раз, когда те касаются фигуры.
- В зоны попасть нельзя.
- Игроки — капсулы, только пока они пешком. Игрок в транспорте находится внутри коробки транспорта.

## Ответ

Попадание даёт точку, то, во что попали, и поверхность. Некоторые нативы также дают нормаль поверхности, направленную к началу запроса.

| `type` | `hitid` |
| --- | --- |
| `A3D_HIT_MAP` | Модель объекта карты |
| `A3D_HIT_OBJECT` | Физический объект |
| `A3D_HIT_STATIC` | Статический объект |
| `A3D_HIT_PLAYER` | Игрок |
| `A3D_HIT_VEHICLE` | Транспорт |
| `A3D_HIT_WATER` | `0` |
| `A3D_HIT_ACTOR` | Актёр |

`material` — поверхность игры в этой точке, от `0` до `178`. У игроков и актёров это `PED`, у транспорта `CAR`, у сфер и коробок скриптов `DEFAULT`, у воды `0`. См. [Типы попаданий](Hit-Types-ru) и [Поверхности](Surfaces-ru).

## Точность

Точки точны до миллиметра по всей карте. Jolt вычисляет попадание в круглую форму с одинарной точностью, которая на луче длиннее километра ошибается примерно на сантиметр. Поэтому попадание в сферу, капсулу или цилиндр дальше 50 метров перепроверяется повторным лучом на отрезке в два метра вокруг него.

## Стоимость

| Запрос | Время одного вызова |
| --- | --- |
| Луч на 100 метров | 1,6 мкс |
| Прямая видимость на 100 метров | 1,4 мкс |
| Земля под точкой | 1,8 мкс |
| Луч, возвращающий все попадания | 9 мкс |
| Проверка столкновения модели | 2 мкс |
| Конус игроков с проверкой видимости | 2,4 мкс |
| Бросок, который приземляется в 60 метрах | 60 мкс |

Замерено на одном компьютере. См. [Производительность](Performance-ru).
